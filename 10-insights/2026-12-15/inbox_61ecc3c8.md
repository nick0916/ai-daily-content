---
id: inbox_61ecc3c8
date: 2026-12-15
source_ref: "[[00-inbox/2026-12-15/1318-interconnects-can-you-trust-hugging-face-downloads-as-8bbd]]"
title: "Can you trust Hugging Face downloads as a metric of success?"
url: https://www.interconnects.ai/p/can-you-trust-hugging-face-downloads
source: interconnects
published_at: 2026-12-15T12:02:51+00:00
fetched_at: 2026-12-29T13:35:59.893017+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Hugging Face 的下載數不能再直接當成模型採用度指標，因為計數方式變了。 **Why** 下載數長期是開放模型最常用的採用指標，但近幾個月整體下滑，同時本地模型大幅成長，讓分析變得混亂。 **How** Transformers、vLLM 等工具現在會帶 resolve_revision 旗標，若模型已有快取就不再計為下載；CI/CD 等自動化流程的重複下載因此大減。另外 Hugging Face 也對用戶加了流量上限。 **What** vLLM 在 8 月 10 日、Transformers 在 9 月 30 日實作，Diffusers 則在 v0.41.0 成為預設；追蹤的約 1900 個核心模型下載曲線出現 40–50% 的下降。GGUF、MLX、AWQ、GPTQ、ONNX、LiteRT、ModelOpt/NVFP4 等本地模型 2026 年前只是誤差，如今持續加速，預期 12 月創紀錄。"
key_points:
  - "resolve_revision 讓已快取的模型不再計入下載：vLLM 8/10、Transformers 9/30、Diffusers v0.41.0；其他函式庫尚未跟進，預計還要 6–12 個月"
  - "約 1900 個核心模型下載曲線出現 40–50% 的斷崖，作者視為一次性的量測調整，實際使用量仍在快速成長"
  - "本地模型格式（GGUF、MLX、AWQ、GPTQ、ONNX、LiteRT、ModelOpt/NVFP4）2026 年前近乎誤差，現在加速成長，預期 12 月創紀錄"
tags: [hugging-face, download-metrics, open-models, local-llm, gguf]
topics: [foundation_models.open_weights, product_and_org.adoption, engineering.inference]
importance: 3
novelty: 4
insight_quality: 4
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## Can you trust Hugging Face downloads as a metric of success?

Hugging Face 的下載數不能再直接當成模型採用度指標，因為計數方式變了。

**Why** 下載數長期是開放模型最常用的採用指標，但近幾個月整體下滑，同時本地模型大幅成長，讓分析變得混亂。

**How** Transformers、vLLM 等工具現在會帶 resolve_revision 旗標，若模型已有快取就不再計為下載；CI/CD 等自動化流程的重複下載因此大減。另外 Hugging Face 也對用戶加了流量上限。

**What** vLLM 在 8 月 10 日、Transformers 在 9 月 30 日實作，Diffusers 則在 v0.41.0 成為預設；追蹤的約 1900 個核心模型下載曲線出現 40–50% 的下降。GGUF、MLX、AWQ、GPTQ、ONNX、LiteRT、ModelOpt/NVFP4 等本地模型 2026 年前只是誤差，如今持續加速，預期 12 月創紀錄。

### 重點
- resolve_revision 讓已快取的模型不再計入下載：vLLM 8/10、Transformers 9/30、Diffusers v0.41.0；其他函式庫尚未跟進，預計還要 6–12 個月
- 約 1900 個核心模型下載曲線出現 40–50% 的斷崖，作者視為一次性的量測調整，實際使用量仍在快速成長
- 本地模型格式（GGUF、MLX、AWQ、GPTQ、ONNX、LiteRT、ModelOpt/NVFP4）2026 年前近乎誤差，現在加速成長，預期 12 月創紀錄

**原文：** [interconnects](https://www.interconnects.ai/p/can-you-trust-hugging-face-downloads)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

This is part of my new series researching the open model economy & ecosystem. More writing in the series is here (paywalled) and the data is here (freely available). These visuals-heavy posts do not have a voiceover. So-called “downloads” of a model from Hugging Face have long been the most popular adoption metric across the open model ecosystem in its entirety. For a few years, we have carefully monitored the downloads of all the most popular LLMs to understand the growth and balance of influence across open models. In recent months we’ve been seeing two clear (new) trends: An overall slowdown in downloads, calibrating to tooling changes by the Hugging Face team. A large surge in adoption of local models, e.g. GGML Universal File (GGUF) 1 — the most popular format for local models. This has made analytics fairly muddled recently, but it tells some interesting stories about how people are using open models. The other trends, such as small models getting way more downloads than large models, have been easier to control for, with methods like our Relative Adoption Metric (RAM) . Share To start, let us recall the definition of a download, which colloquially can be thought of as any web request to get information from a file in the Hugging Face repository. For the specific definition, see the download docs : Counting the number of downloads for models is not a trivial task, as a single model repository might contain multiple files, including multiple model weight files (e.g., with sharded models) and different formats depending on the library (GGUF, PyTorch, TensorFlow, etc.). To avoid double counting downloads (e.g., counting a single download of a model as multiple downloads), the Hub uses a set of query files that are employed for download counting. No information is sent from the user, and no additional calls are made for this. The count is done server-side as the Hub serves files for downloads. Every HTTP request to these files, including GET and HEAD , will be counted as a download. By default, when no library is specified, the Hub uses config.json as the default query file. Otherwise, the query file depends on each library, and the Hub might examine files such as pytorch_model.bin or adapter_config.json . 1. What caused the download slowdown? There has been one core change in tooling that caused the download numbers to change. Previously, every time a model was loaded with Transformers or vLLM like model.from_pretrained(...) , it would count as a download. Now, these commands pass a flag resolve_revision , which checks for a cached model on the infrastructure. If the model is cached, it no longer counts as a download. With many downloads coming from automated systems like CI/CD, this has caused a meaningful decline in measured downloads across the top models. Here are the specific commits when this changed for vLLM , Transformers , and Diffusers . Other popular libraries have not implemented this yet, which could contribute to why local models are diverging — it will still take 6-12 months for this change to roll out, with many libraries pinning software versions for stability. A second change which we assess to be smaller is Hugging Face implementing a web traffic cap on its users. It tracks downloads/web requests and throttles individuals or orgs above their limit . Together, the downloads we track for “core models” — our classification for models in their full precision across Hugging Face. The downloads per region of the ~1900 models we follow most closely have been declining precipitously since July. The resolve_revision fix was implemented in vLLM on August 10th and in Transformers on September 30th: We still see the overall, meaningful usage of open language models to be growing rapidly, and this is a one-time adjustment to how the ecosystem is measured. We will continue to monitor it at Interconnects and update our analysis tools to accurately represent what “success” is for a model. To visualize the timing of this change, I’ve plotted some of the most popular models overall and how their download trajectories have changed in time with these measurement adjustments. The dashed lines indicate the changes to download methodology. There’s a clear bend in the curve, with a 40-50% reduction in downloads per period of time. The deceleration of open language models is expected to be gradual, as usage is spread across many libraries including vLLM, SGLang, Transformers, and more. For a more specific modality, we can consider two popular open-weight diffusion models. The Hugging Face download change became the default with Diffusers v0.41.0 (Hugging Face’s popular open-source library for diffusion models) and there’s a clear bend in the curve: Subscribe now 2. Local LLMs are taking off On the other side of the downloads equation are so-called “local” models, which we count as being any of GGUF, MLX, AWQ, GPTQ, ONNX, LiteRT, ModelOpt/NVFP4. Before 2026, the downloads of these local variants were a rounding error in our analysis (and much messier to track). Local model adoption has been accelerating all year, and we expect December to be a record month. 
 
 
 Read more

</details>
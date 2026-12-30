---
id: inbox_97a03d95
date: 2026-12-29
source_ref: "[[00-inbox/2026-12-29/1319-lobsters-ai-drawerllm-always-on-local-ai-server-for-a214]]"
title: "DrawerLLM: Always on local AI Server for the tablets sitting in your drawer"
url: https://yazlabs.com/case-studies/drawerllm/
source: lobsters-ai
published_at: 2026-12-29T04:56:55-06:00
fetched_at: 2026-12-29T14:06:18.949686+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "把閒置的 Android 手機或平板變成 24/7 本地 LLM 推論伺服器。 **Why** 作者想在不買昂貴硬體、也不訂雲端服務的前提下執行大型語言模型。 **How** 使用 llama.cpp 搭配 Vulkan GPU offload，以 UFS 快閃記憶體串流載入大型 MoE 模型，並可直接從 Hugging Face 下載 GGUF 模型。 **What** App 對外提供 OpenAI 相容 API，透過 Wi-Fi 服務，無外部相依；作者正徵求不同 Android 裝置的穩定性與聊天延遲回饋，原文未提供效能數字。"
key_points:
  - "基於 llama.cpp 與 Vulkan GPU offload，對外提供 OpenAI 相容 API"
  - "以 UFS flash streaming 支援大型 MoE 模型，可直接下載 Hugging Face GGUF"
  - "作者徵求不同 Android 裝置的穩定性與延遲回饋；原文無量化效能數據"
tags: [local-llm, llama-cpp, android, edge-inference, openai-compatible]
topics: [engineering.inference]
importance: 2
novelty: 2
insight_quality: 2
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## DrawerLLM: Always on local AI Server for the tablets sitting in your drawer

把閒置的 Android 手機或平板變成 24/7 本地 LLM 推論伺服器。

**Why** 作者想在不買昂貴硬體、也不訂雲端服務的前提下執行大型語言模型。

**How** 使用 llama.cpp 搭配 Vulkan GPU offload，以 UFS 快閃記憶體串流載入大型 MoE 模型，並可直接從 Hugging Face 下載 GGUF 模型。

**What** App 對外提供 OpenAI 相容 API，透過 Wi-Fi 服務，無外部相依；作者正徵求不同 Android 裝置的穩定性與聊天延遲回饋，原文未提供效能數字。

### 重點
- 基於 llama.cpp 與 Vulkan GPU offload，對外提供 OpenAI 相容 API
- 以 UFS flash streaming 支援大型 MoE 模型，可直接下載 Hugging Face GGUF
- 作者徵求不同 Android 裝置的穩定性與延遲回饋；原文無量化效能數據

**原文：** [lobsters-ai](https://yazlabs.com/case-studies/drawerllm/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

I built DrawerLLM because I wanted to run large language models locally without buying expensive hardware or relying on cloud subscriptions. It turns any idle Android phone or tablet into a silent, 24/7 OpenAI-compatible inference server using llama.cpp and Vulkan GPU offload. 
 The app handles UFS flash streaming for large MoE models and supports direct Hugging Face GGUF downloads, so you can serve your own models over Wi-Fi with no external dependencies. I'm looking for feedback on stability across different Android devices and how the latency feels in real-world chat scenarios. 
 Comments

</details>
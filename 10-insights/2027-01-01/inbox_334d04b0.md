---
id: inbox_334d04b0
date: 2027-01-01
source_ref: "[[00-inbox/2027-01-01/0646-medium-tag-llm-why-qwen-s-27b-model-needs-more-gpu-memo-f582]]"
title: "Why Qwen's 27B Model Needs More GPU Memory per Chat Token Than the 397B"
url: https://pub.towardsai.net/why-qwens-27b-model-needs-more-gpu-memory-per-chat-token-than-the-397b-deac2f15cab8?source=rss------large_language_models-5
source: medium-tag-llm
published_at: 2027-01-01T03:23:20+00:00
fetched_at: 2027-01-01T06:52:10.938074+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "比較 Qwen 27B 與 397B 發現，小模型每個聊天 token 反而比大模型更吃 GPU 記憶體。 **Why** 推估 GPU 能服務多少使用者，需要知道每個 token 的記憶體成本。 **How** 以 73 行腳本讀取 config.json，計算 GPU 可容納的使用者數。 **What** 27B 每個 token 佔 64 KB，397B 每個 token 佔 30 KB。"
key_points:
  - "Qwen 27B 每個 token 佔 64 KB，397B 每個 token 佔 30 KB"
  - "以 73 行腳本讀取 config.json 估算 GPU 可容納的使用者數"
  - "單 token 記憶體成本與模型參數量的直覺相反"
tags: [qwen, gpu-memory-per-token, inference-capacity]
topics: [foundation_models.open_weights, engineering.inference]
importance: 3
novelty: 3
insight_quality: 4
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## Why Qwen's 27B Model Needs More GPU Memory per Chat Token Than the 397B

比較 Qwen 27B 與 397B 發現，小模型每個聊天 token 反而比大模型更吃 GPU 記憶體。

**Why** 推估 GPU 能服務多少使用者，需要知道每個 token 的記憶體成本。

**How** 以 73 行腳本讀取 config.json，計算 GPU 可容納的使用者數。

**What** 27B 每個 token 佔 64 KB，397B 每個 token 佔 30 KB。

### 重點
- Qwen 27B 每個 token 佔 64 KB，397B 每個 token 佔 30 KB
- 以 73 行腳本讀取 config.json 估算 GPU 可容納的使用者數
- 單 token 記憶體成本與模型參數量的直覺相反

**原文：** [medium-tag-llm](https://pub.towardsai.net/why-qwens-27b-model-needs-more-gpu-memory-per-chat-token-than-the-397b-deac2f15cab8?source=rss------large_language_models-5)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

A 73-line script reads config.json and tells you how many users fit on your GPU. The 27B stores 64 KB per token; the 397B, 30 KB. Continue reading on Towards AI »

</details>
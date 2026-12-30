---
id: inbox_95e6276c
date: 2026-12-18
source_ref: "[[00-inbox/2026-12-18/1318-openai-blog-how-we-built-intelligent-ui-in-chatgpt-8a8f]]"
title: "How we built Intelligent UI in ChatGPT"
url: https://openai.com/index/how-we-built-intelligent-ui
source: openai-blog
published_at: 2026-12-18T08:00:00+00:00
fetched_at: 2026-12-29T13:28:42.786974+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓 ChatGPT 的回答不只是文字，而是能直接長出可互動介面。 **How** 採用新的回應格式，由伺服器端 compiler 處理，再交給客戶端 runtime 與各平台原生 renderer 呈現。 **What** OpenAI 分享 ChatGPT 中 Intelligent UI 的建置方式，架構包含新 response format、server-side compiler、client runtime 與 platform-native renderers。
```mermaid
flowchart LR
 A[新回應格式] --> B[Server-side compiler]
 B --> C[Client runtime]
 C --> D[Platform-native renderers]
```"
key_points:
  - "新的 response format 描述介面內容"
  - "server-side compiler 在伺服器端編譯"
  - "client runtime 搭配各平台原生 renderer 呈現"
tags: [intelligent-ui, chatgpt, generative-ui, architecture]
topics: [engineering.architecture, product_and_org.product]
importance: 3
novelty: 3
insight_quality: 3
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## How we built Intelligent UI in ChatGPT

讓 ChatGPT 的回答不只是文字，而是能直接長出可互動介面。

**How** 採用新的回應格式，由伺服器端 compiler 處理，再交給客戶端 runtime 與各平台原生 renderer 呈現。

**What** OpenAI 分享 ChatGPT 中 Intelligent UI 的建置方式，架構包含新 response format、server-side compiler、client runtime 與 platform-native renderers。
```mermaid
flowchart LR
 A[新回應格式] --> B[Server-side compiler]
 B --> C[Client runtime]
 C --> D[Platform-native renderers]
```

### 重點
- 新的 response format 描述介面內容
- server-side compiler 在伺服器端編譯
- client runtime 搭配各平台原生 renderer 呈現

**原文：** [openai-blog](https://openai.com/index/how-we-built-intelligent-ui)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Learn how OpenAI built Intelligent UI in ChatGPT using a new response format, server-side compiler, client runtime, and platform-native renderers.

</details>
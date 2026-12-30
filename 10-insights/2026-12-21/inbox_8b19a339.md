---
id: inbox_8b19a339
date: 2026-12-21
source_ref: "[[00-inbox/2026-12-21/1318-simon-willison-fetching-and-streaming-user-provided-url-9b28]]"
title: "Fetching and streaming user-provided URLs with safehttpx"
url: https://simonwillison.net/2026/Dec/21/safehttpx-evaluation/
source: simon-willison
published_at: 2026-12-21T04:55:00+00:00
fetched_at: 2026-12-29T13:32:24.442531+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓網頁應用安全地抓取使用者提供的網址，避免被當成攻擊跳板。 **Why** 使用者觸發的 HTTP 請求有多種風險：SSRF（例如存取 AWS 的 169.254.169.254 metadata 端點）、惡意超大回應或刻意慢速回傳的 tarpit URL，以及 DNS rebinding 攻擊。 **How** Simon 找到 Gradio 基於 httpx2 重新改寫的 Python 函式庫 safehttpx，並讓 Codex + GPT-6.3 Astra 評估該函式庫。 **What** 產出一份 safehttpx 的研究報告，評估它能否處理上述 SSRF、大回應、tarpit、DNS rebinding 等問題。"
key_points:
  - "使用者提供 URL 的三類主要風險：SSRF（如 AWS 169.254.169.254）、超大或 tarpit 慢速回應、DNS rebinding"
  - "safehttpx 是 Gradio 近期基於 httpx2 重寫的 Python 函式庫"
  - "評估方式是用 Codex + GPT-6.3 Astra 產出研究報告"
tags: [ssrf, safehttpx, dns-rebinding, python, httpx]
topics: [security, agents.coding_agents]
importance: 3
novelty: 3
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## Fetching and streaming user-provided URLs with safehttpx

讓網頁應用安全地抓取使用者提供的網址，避免被當成攻擊跳板。

**Why** 使用者觸發的 HTTP 請求有多種風險：SSRF（例如存取 AWS 的 169.254.169.254 metadata 端點）、惡意超大回應或刻意慢速回傳的 tarpit URL，以及 DNS rebinding 攻擊。

**How** Simon 找到 Gradio 基於 httpx2 重新改寫的 Python 函式庫 safehttpx，並讓 Codex + GPT-6.3 Astra 評估該函式庫。

**What** 產出一份 safehttpx 的研究報告，評估它能否處理上述 SSRF、大回應、tarpit、DNS rebinding 等問題。

### 重點
- 使用者提供 URL 的三類主要風險：SSRF（如 AWS 169.254.169.254）、超大或 tarpit 慢速回應、DNS rebinding
- safehttpx 是 Gradio 近期基於 httpx2 重寫的 Python 函式庫
- 評估方式是用 Codex + GPT-6.3 Astra 產出研究報告

**原文：** [simon-willison](https://simonwillison.net/2026/Dec/21/safehttpx-evaluation/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Research: Fetching and streaming user-provided URLs with safehttpx 
 Making user-initiated HTTP requests from inside a web application is a surprisingly gnarly problem. 
 You need to consider attacks like Server-side request forgery , where an attacker uses your server to proxy access to something they could not otherwise access, such as the AWS EC2 http://169.254.169.254/latest/meta-data/ endpoint. 
 You need protection against maliciously large responses, or tarpit URLs that tie up your client by trickling back content at a deliberately slow speed. 
 You need to watch out for DNS rebinding attacks , where you resolve DNS from an attacker's server which then switches the response to something malicious in between your initial check and your final response. 
 I went looking for a Python library for this and found safehttpx , recently reworked on top of httpx2 by Gradio. Here's a research report where I had Codex + GPT-6.3 Astra evaluate the library for me. 
 
 
 Tags: sandboxing , python , httpx

</details>
---
id: inbox_8ae763c4
date: 2026-12-31
source_ref: "[[00-inbox/2026-12-31/0646-infoq-main-nuxt-4-7-ships-with-experimental-nitro-v-8a2e]]"
title: "Nuxt 4.7 Ships with Experimental Nitro v3 Support, WebMCP for AI Agents, and Major Performance Gains"
url: https://www.infoq.com/news/2026/12/nuxt-4-7-mcp/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: infoq-main
published_at: 2026-12-31T07:06:00+00:00
fetched_at: 2027-01-01T06:50:46.053787+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Nuxt 新版讓網站能把功能以工具形式開放給瀏覽器內的 AI agent。 **What** Nuxt 4.7 加入實驗性 Nitro v3 支援（安裝 nitro 套件啟用）、給瀏覽器內 AI agent 用的實驗性 WebMCP 工具，以及 runtime config 的 Standard Schema 驗證。route rule 匹配行為有變更，SSR 更快、server 輸出更小，並修補三個安全問題（含 _payload.json 洩漏）；需要 Vue ^3.5.46。"
key_points:
  - "實驗性 Nitro v3 支援與 WebMCP 工具（供瀏覽器內 AI agent）"
  - "修補三個安全問題，包含 _payload.json leak"
  - "route rule 匹配變更，並要求 Vue ^3.5.46（升級需注意）"
tags: [nuxt, webmcp, nitro-v3, vue]
topics: [agents.mcp, engineering.architecture]
importance: 2
novelty: 3
insight_quality: 2
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## Nuxt 4.7 Ships with Experimental Nitro v3 Support, WebMCP for AI Agents, and Major Performance Gains

Nuxt 新版讓網站能把功能以工具形式開放給瀏覽器內的 AI agent。

**What** Nuxt 4.7 加入實驗性 Nitro v3 支援（安裝 nitro 套件啟用）、給瀏覽器內 AI agent 用的實驗性 WebMCP 工具，以及 runtime config 的 Standard Schema 驗證。route rule 匹配行為有變更，SSR 更快、server 輸出更小，並修補三個安全問題（含 _payload.json 洩漏）；需要 Vue ^3.5.46。

### 重點
- 實驗性 Nitro v3 支援與 WebMCP 工具（供瀏覽器內 AI agent）
- 修補三個安全問題，包含 _payload.json leak
- route rule 匹配變更，並要求 Vue ^3.5.46（升級需注意）

**原文：** [infoq-main](https://www.infoq.com/news/2026/12/nuxt-4-7-mcp/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Nuxt 4.7 adds experimental Nitro v3 support, enabled by installing the nitro package, along with experimental WebMCP tools for in-browser AI agents and Standard Schema validation for runtime config. It changes route rule matching, improves SSR speed and reduces server output size, and patches three security issues, including a _payload.json leak. Vue ^3.5.46 is now required. By Daniel Curtis

</details>
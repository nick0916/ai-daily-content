---
id: inbox_71a8ed14
date: 2026-12-18
source_ref: "[[00-inbox/2026-12-18/1318-simon-willison-datasette-unsafe-root-for-all-0-1a0-9de0]]"
title: "datasette-unsafe-root-for-all 0.1a0"
url: https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/
source: simon-willison
published_at: 2026-12-18T15:33:37+00:00
fetched_at: 2026-12-29T13:32:41.181744+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "一個讓每個請求都自動以 root 身分登入的 Datasette 外掛，方便本機開發測試。 **Why** 作者在本機開發伺服器上想快速取得 root session 來測試新外掛。 **How** 外掛只實作 actor_from_request hook，固定回傳 {\"id\": \"root\"}；搭配 uvx 一行指令即可啟動。 **What** datasette-unsafe-root-for-all 0.1a0 發布，用 `uvx --with datasette-unsafe-root-for-all datasette --root` 執行；名稱即警示，僅適合本機開發而非正式環境。"
key_points:
  - "整個外掛只有 actor_from_request hook，回傳 {\"id\": \"root\"}"
  - "啟動指令：`uvx --with datasette-unsafe-root-for-all datasette --root`"
  - "名稱含 unsafe，用於本機開發測試新外掛"
tags: [datasette, uv, plugin, local-development, release]
topics: [engineering.architecture]
importance: 1
novelty: 2
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## datasette-unsafe-root-for-all 0.1a0

一個讓每個請求都自動以 root 身分登入的 Datasette 外掛，方便本機開發測試。

**Why** 作者在本機開發伺服器上想快速取得 root session 來測試新外掛。

**How** 外掛只實作 actor_from_request hook，固定回傳 {"id": "root"}；搭配 uvx 一行指令即可啟動。

**What** datasette-unsafe-root-for-all 0.1a0 發布，用 `uvx --with datasette-unsafe-root-for-all datasette --root` 執行；名稱即警示，僅適合本機開發而非正式環境。

### 重點
- 整個外掛只有 actor_from_request hook，回傳 {"id": "root"}
- 啟動指令：`uvx --with datasette-unsafe-root-for-all datasette --root`
- 名稱含 unsafe，用於本機開發測試新外掛

**原文：** [simon-willison](https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Release: datasette-unsafe-root-for-all 0.1a0 
 A really simple Datasette plugin - here's the full implementation: 
 from datasette import hookimpl 

 @ hookimpl 
 def actor_from_request ():
 return { "id" : "root" } 

 I found myself wanting this for my local development servers - running this to get a root session for all requests is useful for testing new plugins: 
 uvx --with datasette-unsafe-root-for-all datasette --root
 
 
 
 Tags: datasette , uv

</details>
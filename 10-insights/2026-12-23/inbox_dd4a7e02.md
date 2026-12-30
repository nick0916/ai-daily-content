---
id: inbox_dd4a7e02
date: 2026-12-23
source_ref: "[[00-inbox/2026-12-23/1318-simon-willison-datasette-edit-datasette-advent-day-23-533e]]"
title: "Datasette Edit (Datasette Advent Day 23)"
url: https://simonwillison.net/2026/Dec/23/datasette-edit/
source: simon-willison
published_at: 2026-12-23T23:55:15+00:00
fetched_at: 2026-12-29T13:32:03.529203+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓你在瀏覽器裡直接編輯、清理 SQLite 檔案，資料不離開本機。 **Why** 處理私人資料庫檔案時，不想把檔案上傳到伺服器。 **How** 由 Datasette Lite 演進而來，用 WebAssembly 與 Pyodide 讓編輯工具完全在瀏覽器內執行；可選擇接上 Datasette Agent 後端，透過使用者自己的 OpenRouter 帳號做 AI 探索與清理。 **What** Datasette Edit（edit.datasette.io）是 Datasette Advent 第 23 天介紹的工具，用於建立、修改與清理 SQLite 資料庫檔案。"
key_points:
  - "Datasette Edit 位於 edit.datasette.io，用於建立、修改、清理 SQLite 檔案"
  - "由 Datasette Lite 演進，編輯工具以 WebAssembly + Pyodide 完全在瀏覽器內執行"
  - "可選 AI 功能：Datasette Agent 後端搭配使用者既有的 OpenRouter 帳號"
tags: [datasette, sqlite, webassembly, pyodide, openrouter]
topics: [product_and_org.product]
importance: 2
novelty: 3
insight_quality: 2
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## Datasette Edit (Datasette Advent Day 23)

讓你在瀏覽器裡直接編輯、清理 SQLite 檔案，資料不離開本機。

**Why** 處理私人資料庫檔案時，不想把檔案上傳到伺服器。

**How** 由 Datasette Lite 演進而來，用 WebAssembly 與 Pyodide 讓編輯工具完全在瀏覽器內執行；可選擇接上 Datasette Agent 後端，透過使用者自己的 OpenRouter 帳號做 AI 探索與清理。

**What** Datasette Edit（edit.datasette.io）是 Datasette Advent 第 23 天介紹的工具，用於建立、修改與清理 SQLite 資料庫檔案。

### 重點
- Datasette Edit 位於 edit.datasette.io，用於建立、修改、清理 SQLite 檔案
- 由 Datasette Lite 演進，編輯工具以 WebAssembly + Pyodide 完全在瀏覽器內執行
- 可選 AI 功能：Datasette Agent 後端搭配使用者既有的 OpenRouter 帳號

**原文：** [simon-willison](https://simonwillison.net/2026/Dec/23/datasette-edit/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Datasette Edit (Datasette Advent Day 23) 
Datasette Edit (at edit.datasette.io ) provides a new way to use Datasette that's designed to help create, modify, and clean SQLite database files. 
 Datasette Edit evolved from Datasette Lite - Datasette in your browser using WebAssembly and Pyodide - but with the new goal of supporting private file manipulation using editing tools that run entirely in your browser. 
 Datasette Edit can optionally provide AI-powered exploration and cleaning operations, using a Datasette Agent backend that runs against your existing OpenRouter account. 
 

 Tags: projects , youtube , datasette , webassembly , pyodide , datasette-lite , openrouter , datasette-agent

</details>
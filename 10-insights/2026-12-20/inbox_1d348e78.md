---
id: inbox_1d348e78
date: 2026-12-20
source_ref: "[[00-inbox/2026-12-20/1318-simon-willison-the-web-component-datasette-advent-day-2-9dea]]"
title: "The Web Component (Datasette Advent Day 20)"
url: https://simonwillison.net/2026/Dec/20/datasette-lite-web-component/
source: simon-willison
published_at: 2026-12-20T22:50:17+00:00
fetched_at: 2026-12-29T13:32:24.443254+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Datasette Lite 現在可當作 Web Component 嵌入任何網站。 **Why** 過去自行託管 Datasette Lite 缺乏文件，流程複雜。 **How** Datasette Lite 以 Pyodide 與 WebAssembly 在瀏覽器內執行 Datasette，Simon 將其打包成可用 npm 安裝或從 CDN 載入的元件。 **What** 新發布 datasette-lite npm 套件，並提供設定工具 UI，產生可貼到應用程式中、從 UNPKG 載入並顯示自有資料的 HTML。這是 Datasette Advent 第 20 天內容。"
key_points:
  - "datasette-lite npm 套件把 Datasette Lite 變成可重複使用的 Web Component"
  - "可用 npm 安裝或直接從 CDN（UNPKG）載入"
  - "新的設定工具 UI 會產生可直接貼上的 HTML"
tags: [datasette-lite, web-components, pyodide, webassembly, npm]
topics: [product_and_org.product]
importance: 2
novelty: 2
insight_quality: 3
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## The Web Component (Datasette Advent Day 20)

Datasette Lite 現在可當作 Web Component 嵌入任何網站。

**Why** 過去自行託管 Datasette Lite 缺乏文件，流程複雜。

**How** Datasette Lite 以 Pyodide 與 WebAssembly 在瀏覽器內執行 Datasette，Simon 將其打包成可用 npm 安裝或從 CDN 載入的元件。

**What** 新發布 datasette-lite npm 套件，並提供設定工具 UI，產生可貼到應用程式中、從 UNPKG 載入並顯示自有資料的 HTML。這是 Datasette Advent 第 20 天內容。

### 重點
- datasette-lite npm 套件把 Datasette Lite 變成可重複使用的 Web Component
- 可用 npm 安裝或直接從 CDN（UNPKG）載入
- 新的設定工具 UI 會產生可直接貼上的 HTML

**原文：** [simon-willison](https://simonwillison.net/2026/Dec/20/datasette-lite-web-component/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

The Web Component (Datasette Advent Day 20) 
 Datasette Lite runs Datasette entirely in your web browser using Pyodide and WebAssembly - see this previous video for more on how that works. 
 Until recently, self-hosting Datasette Lite on your own site has been an undocumented and convoluted process. I've just released a datasette-lite npm package which turns Datasette Lite into a reusable Web Component - something you can install with npm or load directly from a CDN. 
 The new Datasette Lite Web Component configuration tool provides a UI for configuring Datasette Lite plus copy-paste HTML you can drop into any application to load it from UNPKG and display your own data. 
 

 Tags: youtube , datasette , web-components , datasette-lite

</details>
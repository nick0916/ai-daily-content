---
id: inbox_dcc919b5
date: 2026-12-18
source_ref: "[[00-inbox/2026-12-18/1318-simon-willison-search-open-data-portals-and-import-data-5af0]]"
title: "Search open data portals and import data into Datasette (Datasette Advent Day 18)"
url: https://simonwillison.net/2026/Dec/18/search-open-data-portals/
source: simon-willison
published_at: 2026-12-18T21:31:00+00:00
fetched_at: 2026-12-29T13:32:41.176346+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "貼上網址或搜尋政府開放資料，就能直接把資料匯入 Datasette 變成可查詢的表。 **What** Datasette Advent 第 18 天介紹兩個新外掛：datasette-import-from-url 提供 UI，可貼上 CSV、TSV、JSON 的 URL 匯入成資料表；datasette-open-data-search 搜尋 Socrata 政府開放資料入口網站的資料網址，並預先填入 import-from-url 表單以啟動匯入。兩者可直接在瀏覽器的 Datasette Lite 試用。"
key_points:
  - "datasette-import-from-url：貼 CSV/TSV/JSON 網址即可匯入成表"
  - "datasette-open-data-search：搜尋 Socrata 政府開放資料入口網站，並預填匯入表單"
  - "可在瀏覽器的 Datasette Lite 直接試用"
tags: [datasette, open-data, datasette-lite, plugin, socrata]
topics: [product_and_org.product]
importance: 1
novelty: 2
insight_quality: 2
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## Search open data portals and import data into Datasette (Datasette Advent Day 18)

貼上網址或搜尋政府開放資料，就能直接把資料匯入 Datasette 變成可查詢的表。

**What** Datasette Advent 第 18 天介紹兩個新外掛：datasette-import-from-url 提供 UI，可貼上 CSV、TSV、JSON 的 URL 匯入成資料表；datasette-open-data-search 搜尋 Socrata 政府開放資料入口網站的資料網址，並預先填入 import-from-url 表單以啟動匯入。兩者可直接在瀏覽器的 Datasette Lite 試用。

### 重點
- datasette-import-from-url：貼 CSV/TSV/JSON 網址即可匯入成表
- datasette-open-data-search：搜尋 Socrata 政府開放資料入口網站，並預填匯入表單
- 可在瀏覽器的 Datasette Lite 直接試用

**原文：** [simon-willison](https://simonwillison.net/2026/Dec/18/search-open-data-portals/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Search open data portals and import data into Datasette (Datasette Advent Day 18) 
Two new plugins for Datasette Advent today: 
 
 datasette-import-from-url provides a UI for pasting in a URL to CSV, TSV, and JSON data to import into a table 
 datasette-open-data-search searches Socrata government open data portals for URLs to data, then pre-populates the import-from-url form to kick off those imports. 
 
 You can try them out directly in Datasette Lite in your browser. 
 

 Tags: open-data , youtube , datasette , datasette-lite

</details>
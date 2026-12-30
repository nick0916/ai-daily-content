---
id: inbox_616ba706
date: 2026-12-29
source_ref: "[[00-inbox/2026-12-29/1319-infoq-main-article-feeding-enterprise-knowledge-int-d1e0]]"
title: "Article: Feeding Enterprise Knowledge Into RAG Systems: From Confluence to Markdown to AI Search"
url: https://www.infoq.com/articles/feeding-enterprise-knowledge-rag-systems/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: infoq-main
published_at: 2026-12-29T11:00:00+00:00
fetched_at: 2026-12-29T13:44:46.502816+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "把企業 Confluence 內容轉成可互相連結的 Markdown，再做成 RAG 檢索並以 MCP 提供給 AI 客戶端。 **How** 流程包含感知圖結構的爬取、ADF 轉換、連結改寫與增量同步，之後用 SQLite 做 chunking 與混合檢索。 **What** InfoQ 文章（作者 Gabor Koos）介紹這條從 Confluence 到 Markdown 再到 AI 搜尋的管線，並透過 MCP 整合讓 AI 客戶端取得可追溯的搜尋結果，同時可供人工搜尋與 RAG 使用。"
key_points:
  - "資料準備：圖感知爬取、ADF 轉 Markdown、連結改寫、增量同步"
  - "檢索層：以 SQLite 做 chunking 與混合檢索"
  - "透過 MCP 把可追溯的搜尋結果提供給 AI 客戶端"
tags: [rag, confluence, mcp, hybrid-retrieval, sqlite]
topics: [engineering.rag, agents.mcp]
importance: 2
novelty: 2
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## Article: Feeding Enterprise Knowledge Into RAG Systems: From Confluence to Markdown to AI Search

把企業 Confluence 內容轉成可互相連結的 Markdown，再做成 RAG 檢索並以 MCP 提供給 AI 客戶端。

**How** 流程包含感知圖結構的爬取、ADF 轉換、連結改寫與增量同步，之後用 SQLite 做 chunking 與混合檢索。

**What** InfoQ 文章（作者 Gabor Koos）介紹這條從 Confluence 到 Markdown 再到 AI 搜尋的管線，並透過 MCP 整合讓 AI 客戶端取得可追溯的搜尋結果，同時可供人工搜尋與 RAG 使用。

### 重點
- 資料準備：圖感知爬取、ADF 轉 Markdown、連結改寫、增量同步
- 檢索層：以 SQLite 做 chunking 與混合檢索
- 透過 MCP 把可追溯的搜尋結果提供給 AI 客戶端

**原文：** [infoq-main](https://www.infoq.com/articles/feeding-enterprise-knowledge-rag-systems/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

This article presents a pipeline that turns enterprise Confluence content into an interlinked Markdown corpus for human search and retrieval-augmented generation. It details graph-aware crawling, ADF conversion, link rewriting, and incremental synchronization, followed by SQLite-based chunking and hybrid retrieval. An MCP integration exposes traceable search results to AI clients. By Gabor Koos

</details>
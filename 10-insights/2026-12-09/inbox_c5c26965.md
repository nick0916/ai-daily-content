---
id: inbox_c5c26965
date: 2026-12-09
source_ref: "[[00-inbox/2026-12-09/1319-substack-lennys-newsletter-how-metaview-hit-90-ai-adoption-company-5bf2]]"
title: "How Metaview hit 90% AI adoption company-wide | Nick Mayhew"
url: https://www.lennysnewsletter.com/p/how-metaview-hit-90-ai-adoption-company
source: substack-lennys-newsletter
published_at: 2026-12-09T13:02:44+00:00
fetched_at: 2026-12-29T13:42:04.588170+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "一家公司把 AI 使用率從不到兩成推到近九成，關鍵是追蹤實際用法、讓非工程師自己做資料系統。 **Why** Metaview 原本的內部追蹤只有一份只有一個人看得懂的主試算表。 **How** 營運與財務團隊用 Claude Code 把資料搬進分析資料庫，再包成 MCP，任何人都能用白話提問並取得即時公司資料。 **What** Metaview 的 Nick Mayhew 現場展示查詢，結果顯示週 AI 使用率 88，並有依團隊與工具拆分的每週儀表板。內部 Slack 程式 agent Rook 累計超過 3,500 個 session、合併 1,600 個 PR。他提到 10、11 月的使用量跳升與 Opus 5.5 有關，並預期 2027 年的重點是 agent 成本最佳化。"
key_points:
  - "依工具追蹤使用量比計算授權數更能看出實際採用情況；週使用率 88%"
  - "財務與營運團隊用 Claude Code 建分析資料庫並包成 MCP，取代單人掌握的主試算表"
  - "Rook：3,500 個 session、1,600 個合併 PR；預期 2027 年是 agent 成本最佳化之年"
tags: [ai-adoption, metaview, mcp, claude-code, internal-agents]
topics: [product_and_org.adoption, agents.mcp, agents.coding_agents]
importance: 3
novelty: 3
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## How Metaview hit 90% AI adoption company-wide | Nick Mayhew

一家公司把 AI 使用率從不到兩成推到近九成，關鍵是追蹤實際用法、讓非工程師自己做資料系統。

**Why** Metaview 原本的內部追蹤只有一份只有一個人看得懂的主試算表。

**How** 營運與財務團隊用 Claude Code 把資料搬進分析資料庫，再包成 MCP，任何人都能用白話提問並取得即時公司資料。

**What** Metaview 的 Nick Mayhew 現場展示查詢，結果顯示週 AI 使用率 88，並有依團隊與工具拆分的每週儀表板。內部 Slack 程式 agent Rook 累計超過 3,500 個 session、合併 1,600 個 PR。他提到 10、11 月的使用量跳升與 Opus 5.5 有關，並預期 2027 年的重點是 agent 成本最佳化。

### 重點
- 依工具追蹤使用量比計算授權數更能看出實際採用情況；週使用率 88%
- 財務與營運團隊用 Claude Code 建分析資料庫並包成 MCP，取代單人掌握的主試算表
- Rook：3,500 個 session、1,600 個合併 PR；預期 2027 年是 agent 成本最佳化之年

**原文：** [substack-lennys-newsletter](https://www.lennysnewsletter.com/p/how-metaview-hit-90-ai-adoption-company)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Nick Mayhew is a Member of Product Staff at Metaview, which builds AI agents for recruiters. When he joined about two years ago, Metaview ran its internal tracking from one master spreadsheet that only one person really understood. Since then, Metaview’s ops team and head of finance have used Claude Code to move that data into an analytics database wrapped in an MCP, so anyone can ask questions in plain English and get answers from live company data. In this episode, Nick demos a live query showing 88% weekly AI adoption and a week-by-week dashboard by team and tool, then shows Rook, Metaview’s internal Slack coding agent with over 3,500 sessions and 1,600 merged PRs. Listen or watch on YouTube , Spotify , or Apple Podcasts What you’ll learn: Why tracking AI use by tool tells you more than counting licenses How ops and finance built the analytics warehouse with Claude Code The MCP that lets anyone query company data in plain English How Metaview’s head of finance started shipping PRs Build vs. buy: what Metaview learned from developing Rook The October/November adoption jump and the Opus 5.5 moment Why 2027 is about agent cost optimization Why leaders need to build agents hands-on Brought to you by: WorkOS —Make your app enterprise-ready, with SSO, SCIM, RBAC, and more Auros —The human network behind AI In this episode, we cover: ( 00:00 ) Intro ( 01:53 ) Sub-20% to 90%: the adoption curve ( 03:48 ) From spreadsheets to a database anyone can query ( 12:23 ) Live query: AI adoption by department ( 16:38 ) Breaking down Claude Chat vs. Claude Code vs. Cowork ( 18:08 ) SDR usage breakdown ( 18:42 ) Building the week-by-week dashboard ( 20:43 ) What drove the October/November inflection ( 22:28 ) Rook: Metaview’s internal Slack coding agent ( 24:48 ) Build vs. buy: what building Rook actually taught them ( 29:04 ) Why you have to get hands-on to understand agents ( 30:12 ) Cost and optimization: what changes in 2027 ( 33:48 ) What Nick is building and playing with right now ( 36:25 ) Prompting when Claude won’t cooperate Tools referenced: • Claude Code: https://claude.com/product/claude-code • ChatGPT/Codex: https://chatgpt.com • Rook (Metaview’s internal Slack agent): https://www.metaview.ai/resources/blog/how-we-built-one-harness-for-every-metaview-agent • Salesforce: https://www.salesforce.com • Slack: https://slack.com • MCP (Model Context Protocol): https://modelcontextprotocol.io Other references: • Bending Spoons Q3 2026 results (AI inference cost per pull request): https://bendingspoons.com/documents/financials/2026/bsp-20260930x6k-20261119-210314.pdf • Coinbase AI spend vs. token usage chart (Brian Armstrong on X): https://x.com/brian_armstrong/status/2070670644577280109 Where to find Nick: LinkedIn: https://www.linkedin.com/in/nicholas-mayhew/ Metaview: https://metaview.ai Where to find Claire Vo: ChatPRD: https://www.chatprd.ai/ Website: https://clairevo.com/ LinkedIn: https://www.linkedin.com/in/clairevo/ X: https://x.com/clairevo Production and marketing by https://penname.co/ . For inquiries about sponsoring the podcast, email jordan@penname.co.

</details>
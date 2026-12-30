---
id: inbox_caa9fd52
date: 2026-12-28
source_ref: "[[00-inbox/2026-12-28/1319-substack-product-growth-how-to-ai-prototype-live-in-a-meeting-wi-2d26]]"
title: "How to AI Prototype Live in a Meeting, with Dejan Krstic, ex-Group PM at Spotify"
url: https://www.news.aakashg.com/p/dejan-krstic-podcast
source: substack-product-growth
published_at: 2026-12-28T23:30:00+00:00
fetched_at: 2026-12-29T13:43:21.378768+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "PM 在會議中邊聽利害關係人說話，邊讓 AI 機器人即時做出原型，當場一起檢視。 **Why** 利害關係人常用「解法」描述問題，傳統的文件來回很慢，PM 若自己不會做，也無法判斷團隊用 AI 做出的東西好不好。 **How** 把需求轉成「Build this hypothesis」的假設式 prompt（不預設解法），機器人建置時 PM 同步訪談利害關係人（例如問哪些實況主最適合），縮小目標對象；專案與探索文件都放在 GitHub repo，讓文件不會隨程式碼過時；每個 bot 各司其職（Arnold 負責建置，每天與 Morpheus 回報）。 **What** Spotify 前 Group PM Dejan Krstic 在 Aakash Gupta 的 podcast 現場示範：扮演 YouTube 主管要求「實況創作者頁面」，用 Grok Bot 團隊建出原型。他表示 PRD 變成「記錄學到什麼」而非起點，並說明 Grok Bot 與 Cursor、Claude Code 的分工（Claude Code 用於親自動手）。"
key_points:
  - "把利害關係人的需求轉成「Build this hypothesis」假設 prompt、不預設解法；AI 可能需要多於一次 prompt 才能理解假設"
  - "建置等待期間同步訪談利害關係人，用來縮小要為誰而建；先備好自己的設計元件庫可加快建置"
  - "PRD 變成「學到什麼的紀錄」而非起點，所有東西放 GitHub repo 避免探索文件過時；「If I can't build, I can't judge what my team builds with AI」"
tags: [ai-prototyping, product-management, grok-bot, agent-team, prd, podcast]
topics: [product_and_org.product, agents.coding_agents]
importance: 2
novelty: 3
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## How to AI Prototype Live in a Meeting, with Dejan Krstic, ex-Group PM at Spotify

PM 在會議中邊聽利害關係人說話，邊讓 AI 機器人即時做出原型，當場一起檢視。

**Why** 利害關係人常用「解法」描述問題，傳統的文件來回很慢，PM 若自己不會做，也無法判斷團隊用 AI 做出的東西好不好。

**How** 把需求轉成「Build this hypothesis」的假設式 prompt（不預設解法），機器人建置時 PM 同步訪談利害關係人（例如問哪些實況主最適合），縮小目標對象；專案與探索文件都放在 GitHub repo，讓文件不會隨程式碼過時；每個 bot 各司其職（Arnold 負責建置，每天與 Morpheus 回報）。

**What** Spotify 前 Group PM Dejan Krstic 在 Aakash Gupta 的 podcast 現場示範：扮演 YouTube 主管要求「實況創作者頁面」，用 Grok Bot 團隊建出原型。他表示 PRD 變成「記錄學到什麼」而非起點，並說明 Grok Bot 與 Cursor、Claude Code 的分工（Claude Code 用於親自動手）。

### 重點
- 把利害關係人的需求轉成「Build this hypothesis」假設 prompt、不預設解法；AI 可能需要多於一次 prompt 才能理解假設
- 建置等待期間同步訪談利害關係人，用來縮小要為誰而建；先備好自己的設計元件庫可加快建置
- PRD 變成「學到什麼的紀錄」而非起點，所有東西放 GitHub repo 避免探索文件過時；「If I can't build, I can't judge what my team builds with AI」

**原文：** [substack-product-growth](https://www.news.aakashg.com/p/dejan-krstic-podcast)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Dejan Krstic, former Group PM at Spotify, builds a prototype while the stakeholder is still talking. I play a YouTube exec who wants a page for live creators. He turns my ask into a hypothesis prompt, interviews me while his team of Grok Bots builds, and we review the prototype together. Then we get into whether the PRD is dead and why he keeps everything in GitHub. I went further than the episode in the deep dive . Timestamps 0:00 - Intro 1:09 - Why PMs should prototype with stakeholders in the room 2:01 - The stakeholder's ask: a page for live creators 3:21 - Turning the ask into a hypothesis prompt 4:43 - Inside the GitHub repo behind his Grok Bots 6:55 - Interview the stakeholder while it builds 11:04 - Narrowing down who to build for 12:01 - Why the build is slow and how to speed it up 12:53 - Reviewing the YouTube prototype 13:52 - How to run these meetings well 14:16 - Grok Bot vs Cursor and Claude Code 16:15 - More of his bots: Mr. Miyagi, Gordon Gekko, MacGyver 18:09 - Other ways PMs can use Grok Bot 19:16 - Is the PRD dead? 20:00 - Your GitHub repo replaces the doc folder 22:13 - The Spotify-era PM skills that matter less 23:23 - Does every PM need to build? 26:53 - Where designers and staff engineers fit 28:37 - Where to find Dejan Brought to you by Amplitude : The market-leader in product analytics Customer.io : Send smarter messages using your product data Google Antigravity : Google's agentic development platform Product Faculty : Get $550 off their #1 AI PM Certification with code AAKASH550C7 Key takeaways Turn the ask into a hypothesis - Stakeholders explain problems with solutions. Dejan's prompt starts "Build this hypothesis" and leaves the solution open. Use the wait to interview - While the bots built, he asked what works on Kick and which streamers would be the best fit. That narrowed who to build for first. Build your design library first - He's never worked at YouTube, so his bots had to collect the design from outside. With your own components ready, the build goes much faster. Expect a couple of prompts - AI sometimes needs more than one try to understand the hypothesis. Empathy makes the prototype better - "The more you understand where they're coming from and what they need, the better you can build these prototypes." Give each bot a job - Arnold is the only one that builds. The others help with the rest of the development lifecycle, and Arnold checks in daily with Morpheus. Grok Bot and Claude Code do different jobs for him - He orchestrates Grok Bots like a team. He opens Claude Code when he wants to get his hands dirty. The PRD comes last - "I still use PRDs, but they have become a record of what I have learned and not a starting point." Keep everything in the repo - "The moment we touched the code, every discovery document started going out of date." Leaders have to build too - "If I can't build, I can't judge what my team builds with AI."

</details>
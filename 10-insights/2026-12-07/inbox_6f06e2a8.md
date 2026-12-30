---
id: inbox_6f06e2a8
date: 2026-12-07
source_ref: "[[00-inbox/2026-12-07/1319-substack-lennys-newsletter-how-i-ai-how-two-basketball-coaches-use-1ff0]]"
title: "🎙️ How I AI: How two basketball coaches use AI to decide who plays and how to practice"
url: https://www.lennysnewsletter.com/p/how-i-ai-how-two-basketball-coaches
source: substack-lennys-newsletter
published_at: 2026-12-07T16:01:47+00:00
fetched_at: 2026-12-29T13:42:04.590448+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "兩位籃球教練用 Claude Code 做出 AI 助理教練，把比賽數據變成偵察報告與先發建議。 **Why** 每場比賽約產生 120 個數據點，但多數教練不知如何解讀。 **How** 把領域知識寫進提示詞，並為每個統計指標加上簡短說明；教練覆寫建議時會說明原因，請模型重做。 **What** Hoopsalytics 由 Bill Dettering 與 Mike Murphy 共同創辦，能產出偵察報告、陣容推薦與球員評估。早期版本曾把較高的 pace 數字誤判為節奏更快，加上指標說明後修正。原本約六小時的偵察流程（三小時看比賽加三小時拆解）現在只要幾分鐘。"
key_points:
  - "提示詞是編碼專業知識的地方：同一份 box score 可產出泛泛評論或有用的教練判讀"
  - "簡單指標也需領域脈絡：pace 被誤讀，補上每個統計的簡短說明後修正"
  - "偵察流程從約六小時縮到幾分鐘；報告用球員熟悉的用語（room、rhythm、range）"
tags: [hoopsalytics, claude-code, prompt-engineering, domain-expertise, sports-analytics]
topics: [product_and_org.product, agents.coding_agents]
importance: 2
novelty: 3
insight_quality: 4
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## 🎙️ How I AI: How two basketball coaches use AI to decide who plays and how to practice

兩位籃球教練用 Claude Code 做出 AI 助理教練，把比賽數據變成偵察報告與先發建議。

**Why** 每場比賽約產生 120 個數據點，但多數教練不知如何解讀。

**How** 把領域知識寫進提示詞，並為每個統計指標加上簡短說明；教練覆寫建議時會說明原因，請模型重做。

**What** Hoopsalytics 由 Bill Dettering 與 Mike Murphy 共同創辦，能產出偵察報告、陣容推薦與球員評估。早期版本曾把較高的 pace 數字誤判為節奏更快，加上指標說明後修正。原本約六小時的偵察流程（三小時看比賽加三小時拆解）現在只要幾分鐘。

### 重點
- 提示詞是編碼專業知識的地方：同一份 box score 可產出泛泛評論或有用的教練判讀
- 簡單指標也需領域脈絡：pace 被誤讀，補上每個統計的簡短說明後修正
- 偵察流程從約六小時縮到幾分鐘；報告用球員熟悉的用語（room、rhythm、range）

**原文：** [substack-lennys-newsletter](https://www.lennysnewsletter.com/p/how-i-ai-how-two-basketball-coaches)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

How two basketball coaches use AI to decide who plays and how to practice | Bill Dettering and Mike Murphy (Hoopsalytics) Listen now on YouTube • Spotify • Apple Podcasts Brought to you by: WorkOS —Make your app enterprise-ready, with SSO, SCIM, RBAC, and more GiveDirectly —Send cash to the world’s poorest Bill Dettering and Mike Murphy are basketball coaches and co-founders of Hoopsalytics, an AI platform that helps coaches make sense of game data. They show how they used Claude Code to build an AI assistant coach that turns box scores into scouting reports, lineup recommendations, and player evaluations. Then Claire’s son Henry makes his podcast debut with an AI report he built for his coach using Claude and Gamma. Biggest takeaways: Expertise is the moat, and prompts are how you encode it. Bill calls Hoopsalytics’ prompts the “secret sauce.” The same box score can produce generic commentary or a useful coaching read, depending on what the model is told to examine and why it matters. AI makes advanced data useful without requiring an analytics background. Hoopsalytics generates roughly 120 data points per game, but most coaches do not know how to interpret them. The AI translates those numbers into practical advice, such as which five players to put on the court and why. Even simple metrics need domain context. Early versions of the system interpreted a higher pace number as faster play when it actually indicated the opposite. Adding a short explanation of each stat corrected the analysis. The best reports use the language players already know. Mike’s shooting reports are organized around his “three R’s”: room, rhythm, and range. Players see the same terms in their reports that they hear during practice. A six-hour scouting process can now take minutes. Mike used to spend three hours watching an opponent’s games and three more breaking them down. Now coaches can upload several games and ask the AI to explain how the teams match up. AI should support coaching judgment, not replace it. Bill and Mike treat the system as an assistant coach. When Bill overrides a lineup recommendation or Mike corrects a scouting report, they explain why and ask the model to try again. Tech leaders can learn from how coaches manage their teams. Claire’s takeaway is that these coaches may be ahead of many CTOs and VPs when it comes to using performance and chemistry data to decide who works well together. AI can get kids back on the court instead of keeping them on screens. The reports give Bill’s players a clearer sense of what to practice. Claire’s son Henry even printed his report and brought it to his coach. Useful analysis can be fun, too. Bill used AI to create NBA player comparisons for his team, which led to plenty of smiles and teasing. That kind of engagement makes players more likely to pay attention to the feedback. Blog and detailed workflow walkthroughs from this episode: The AI Assistant Coach Still Needs Someone Who Knows Basketball: https://www.chatprd.ai/how-i-ai/the-ai-assistant-coach-still-needs-someone-who-knows-basketball ↳ Create a Kid-Friendly Basketball Team Analysis Presentation: https://www.chatprd.ai/how-i-ai/workflows/create-a-kid-friendly-basketball-team-analysis-presentation ↳ Generate a Basketball Scouting Report and Lineup Recommendation: https://www.chatprd.ai/how-i-ai/workflows/generate-a-basketball-scouting-report-and-lineup-recommendation ↳ Create a Personalized Shooting Analysis and Practice Plan: https://www.chatprd.ai/how-i-ai/workflows/create-a-personalized-shooting-analysis-and-practice-plan If you’re enjoying these episodes, reply and let me know what you’d love to learn more about: AI workflows, hiring, growth, product strategy—anything. Catch you next week, Lenny P.S. Want every new episode delivered the moment it drops? Hit “Follow” on your favorite podcast app.

</details>
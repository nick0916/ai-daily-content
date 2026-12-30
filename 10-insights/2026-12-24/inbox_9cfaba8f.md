---
id: inbox_9cfaba8f
date: 2026-12-24
source_ref: "[[00-inbox/2026-12-24/1318-latent-space-the-death-of-human-code-review-greptile-41da]]"
title: "The Death of Human Code Review? — Greptile CEO Daksh Gupta"
url: https://latent.space/p/greptile/
source: latent-space
published_at: 2026-12-24T19:22:22+00:00
fetched_at: 2026-12-29T13:33:54.289759+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "AI 寫的 PR 讓 AI 來審，重點不再是挑多少毛病，而是每則留言值不值得照做。 **Why** 人看到雞毛蒜皮的留言可以忽略，但 coding agent 會照單全收去改好好的程式，所以 reviewer 的好壞標準要重新定義。 **How** 評分改看三件事：precision（建議值得執行的比例）、recall（把 $8 的審查降到 $0.5 時漏掉哪些 bug）、independence（第二個 agent 能否抓到第一個的錯）；客戶先自己把 reviewer 接回 coding agent 形成修復迴圈，Greptile 再產品化為 Grep Loop。 **What** Greptile CEO Daksh Gupta 受訪，Greptile 發布 v6；官方在自家 Validation Bench 上報告 $1 的 Base review 抓到 69.8% 的嚴重與關鍵 bug。客戶在 Greptile 之前就先授權 bot 自動 merge PR，Daksh 的放行標準取決於 diff 是否碰到 billing。"
key_points:
  - "Code review bot 三項評分：precision、recall（成本降 $8→$0.5 的取捨）、independence（第二個 agent 能否抓到第一個的錯）"
  - "Greptile v6 自家 Validation Bench：$1 Base review 抓到 69.8% 的嚴重與關鍵 bug（廠商自報）"
  - "Grep Loop 源自客戶用法：reviewer 標 bug → agent 推修正 → reviewer 再檢查"
tags: [code-review, greptile, coding-agents, auto-merge, evals]
topics: [agents.coding_agents, engineering.evals, product_and_org.product]
importance: 3
novelty: 3
insight_quality: 4
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## The Death of Human Code Review? — Greptile CEO Daksh Gupta

AI 寫的 PR 讓 AI 來審，重點不再是挑多少毛病，而是每則留言值不值得照做。

**Why** 人看到雞毛蒜皮的留言可以忽略，但 coding agent 會照單全收去改好好的程式，所以 reviewer 的好壞標準要重新定義。

**How** 評分改看三件事：precision（建議值得執行的比例）、recall（把 $8 的審查降到 $0.5 時漏掉哪些 bug）、independence（第二個 agent 能否抓到第一個的錯）；客戶先自己把 reviewer 接回 coding agent 形成修復迴圈，Greptile 再產品化為 Grep Loop。

**What** Greptile CEO Daksh Gupta 受訪，Greptile 發布 v6；官方在自家 Validation Bench 上報告 $1 的 Base review 抓到 69.8% 的嚴重與關鍵 bug。客戶在 Greptile 之前就先授權 bot 自動 merge PR，Daksh 的放行標準取決於 diff 是否碰到 billing。

### 重點
- Code review bot 三項評分：precision、recall（成本降 $8→$0.5 的取捨）、independence（第二個 agent 能否抓到第一個的錯）
- Greptile v6 自家 Validation Bench：$1 Base review 抓到 69.8% 的嚴重與關鍵 bug（廠商自報）
- Grep Loop 源自客戶用法：reviewer 標 bug → agent 推修正 → reviewer 再檢查

**原文：** [latent-space](https://latent.space/p/greptile/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Greptile’s customers gave the bot permission to merge pull requests before Greptile did. The people who built it knew all the ways it could be wrong. If you can, watch the annotated episode on YouTube to see Daksh’s slides, the review comments and Greptile’s flash mob at AI Engineer World’s Fair. We sat down with Daksh Gupta (@dakshgup) , cofounder and CEO of Greptile , to ask which changes he’d let through today. His answer depends a lot on whether the diff touches billing. The first review bot was a customer project In the summer of 2024, a developer at a London medtech company used Greptile’s API to review PRs. By the end of the year, review bots accounted for most of the API usage. Then customers started wiring the reviewer back into their coding agents. Greptile would flag a bug, the agent would push a fix, and Greptile would check again. After watching customers build that loop, the team shipped it as Grep Loop . What does a bad comment cost? A human can roll their eyes at a nitpick and move on. An agent might dutifully rewrite working code. That changes how you’d score a reviewer. 
 Precision. How many of those suggestions were worth acting on? 
 Recall. If you turn down reasoning to get an $8 review down to 50 cents, which bugs slip through? 
 Independence. Will a second agent catch the mistake the first one made? 
 Since we recorded, Greptile released v6 . On its own Validation Bench , Greptile reports that the $1 Base review caught 69.8% of severe and critical bugs. We cover the new numbers in the intro. Further reading · How to Build a Code Review Agent · Greptile’s $50M Series B · How to Kill the Code Review Thanks to our sponsor GiveDirectly , which sends cash directly to families living in poverty so they can decide how to use it. Chapters 00:00 Cold open 00:44 Greptile v6 and Validation Bench 02:25 GiveDirectly · sponsor 03:57 Daksh Gupta on validating code 05:23 Independent review 08:11 Precision & cost 10:28 What counts as a bug? 12:01 The first prototype 14:36 The customer pivot 18:14 Finding pull 22:48 Benchmark’s bet 27:57 Picking a winner 32:29 The agent rewrite 37:40 Codebase context 40:44 A semantic cache 44:08 Tools for agents 46:20 Build vs. buy 49:39 Measuring quality 53:06 Competing with labs 55:43 Buying inference 58:51 Pricing & auto-merge 1:01:34 Author intent 1:04:21 Series B 1:06:41 Scaling engineering 1:10:36 Teams of agents 1:13:28 Grep Loop 1:15:21 Software factories 1:17:33 Security checks 1:19:02 Making work fun 1:21:46 Beyond coding

</details>
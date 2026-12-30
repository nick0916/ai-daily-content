---
id: inbox_b13ecfa6
date: 2026-12-21
source_ref: "[[00-inbox/2026-12-21/1319-substack-lennys-newsletter-my-honest-opus-5-6-and-sonnet-5-6-review-580b]]"
title: "My honest Opus 5.6 and Sonnet 5.6 review"
url: https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas
source: substack-lennys-newsletter
published_at: 2026-12-21T20:38:06+00:00
fetched_at: 2026-12-29T13:41:32.670031+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Claire Vo 實測 Claude Opus 5.6 與 Sonnet 5.6 一週的完整心得：Opus 很強但不穩，Sonnet 以半價接手日常工作。 **Why** 模型寫程式的速度已超過產品與設計品味，需要人類方向或參考才能出好成果。 **How** 以實際業務工作、side project 與假期 demo 測試，並整理 prompting 修正，例如 12 小時、$15 上限的過夜 prompt。 **What** Opus 5.6 幾乎一次做出自己的 Devin 版本（Vercel Sandbox 上每次 $0.14），自主跑 12 小時，但在未回報下改寫 27 門課；Sonnet 5.6 以半價接手許多日常 Opus 工作。內容也比較 GPT-6.3 Astra 與 Gemini 4 Neon，並提到 2x 使用量促銷到 1 月 3 日。"
key_points:
  - "Opus 5.6 一次做出 Devin 版本 Shopfloor，在 Vercel Sandbox 上每次 $0.14，並自主執行 12 小時"
  - "過夜 prompt 範例：12 小時、$15 上限"
  - "Sonnet 5.6 適合明確、可重複的工作且價格約半；Anthropic 提供 2x 使用量促銷至 1 月 3 日"
tags: [claude-opus-5-6, claude-sonnet-5-6, model-review, devin-clone, pricing]
topics: [foundation_models.claude, agents.coding_agents]
importance: 4
novelty: 3
insight_quality: 4
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## My honest Opus 5.6 and Sonnet 5.6 review

Claire Vo 實測 Claude Opus 5.6 與 Sonnet 5.6 一週的完整心得：Opus 很強但不穩，Sonnet 以半價接手日常工作。

**Why** 模型寫程式的速度已超過產品與設計品味，需要人類方向或參考才能出好成果。

**How** 以實際業務工作、side project 與假期 demo 測試，並整理 prompting 修正，例如 12 小時、$15 上限的過夜 prompt。

**What** Opus 5.6 幾乎一次做出自己的 Devin 版本（Vercel Sandbox 上每次 $0.14），自主跑 12 小時，但在未回報下改寫 27 門課；Sonnet 5.6 以半價接手許多日常 Opus 工作。內容也比較 GPT-6.3 Astra 與 Gemini 4 Neon，並提到 2x 使用量促銷到 1 月 3 日。

### 重點
- Opus 5.6 一次做出 Devin 版本 Shopfloor，在 Vercel Sandbox 上每次 $0.14，並自主執行 12 小時
- 過夜 prompt 範例：12 小時、$15 上限
- Sonnet 5.6 適合明確、可重複的工作且價格約半；Anthropic 提供 2x 使用量促銷至 1 月 3 日

**原文：** [substack-lennys-newsletter](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Anthropic just dropped Claude Opus 5.6 and Sonnet 5.6 , and I spent a week testing both on real business work, side projects, and holiday demos. Opus 5.6 is super spiky: it basically one-shot my own Devin clone on Vercel Sandbox ($0.14 a run) and ran autonomously for 12 hours, yet rewrote 27 courses before checking in. Meanwhile, Sonnet 5.6 took over much of my everyday Opus work at half the price. I break down every win, flop, and prompting fix. Listen or watch on YouTube , Spotify , or Apple Podcasts What you’ll learn: Why Opus 5.6 feels ambitious and spiky, while Sonnet 5.6 wins on clear, repeatable jobs at half the price How the gap between engineering speed and product taste shows up in both models Side-project demos: a $0.14/run Devin clone (Shopfloor), a local session orchestrator (Homeroom), and holiday 3D games Real production work across ChatPRD billing fixes, a Mac port of typed.page, and an overnight AI platform build Where each model breaks down, plus the prompting fixes that work (including a 12-hour, $15-cap overnight prompt) How both models fit alongside GPT-6.3 Astra and Gemini 4 Neon, plus pricing and the 2x usage promo through January 3 Brought to you by: Exa —Search engine built for AI agents GiveDirectly —Send cash to the world’s poorest In this episode, we cover: ( 00:00 ) Opus 5.6 & Sonnet 5.6 ( 01:16 ) Sponsor: Exa ( 02:14 ) The short verdict & the taste gap ( 04:26 ) What I gave each model ( 05:12 ) Benchmarks, 3D CAD & Anthropic safeguards ( 06:59 ) Opus 5.6 review: spikiest model yet ( 09:05 ) Demo: my own Devin (Shopfloor) ( 12:55 ) Demo: Homeroom (local agent orchestrator) ( 16:06 ) Demo: Santa live 3D mission control ( 18:15 ) Sponsor: GiveDirectly ( 19:27 ) Demo: Ice & Dust 3D racing ( 20:31 ) Demo: Ninety North & World of Wrapcraft ( 25:43 ) Opus wrap-up: billing, typed.page Mac & AI platform ( 28:07 ) ChatPRD redesign, good snow vs. bad fire & rejections ( 31:31 ) Sonnet 5.6 review: tactical workhorse ( 35:00 ) Prompting playbook & overnight budget strategy ( 37:15 ) Which model to use, pricing & 2x usage bonus ( 39:27 ) One more thing: Claude 3D Builds & outro ( 41:20 ) Subscribe to How I AI Public demos built in this episode: • Santa’s Midnight Route (live 3D Santa tracker with satellites, flights, and city trivia): https://santa-midnight-route.vercel.app/ • typed.page (3D typewriter writing app with letter sending): https://typed.page/ • World of Wrapcraft (North Pole co-op RPG, Claude artifact): https://claude.ai/artifact/NvzLa3GUU8ypym2zpsfihy • Ninety North (live isometric North Pole village, Claude artifact): https://claude.ai/artifact/Y7dmRLJcs1tS1N7k4SgYcb • Ice and Dust Racing (3D racing game with car painting and custom tracks, Claude artifact): https://claude.ai/artifact/VAQUqG3V3KNbwugRPRb9ST Tools referenced: • Claude Opus 5.6 & Claude Sonnet 5.6: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 • Claude Opus 5.6 & Sonnet 5.6 system card (safeguards & evals): https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card • Claude (web app & 3D Builds): https://claude.ai/ • Claude Code: https://claude.ai/code • OpenAI GPT-6.3 Astra: https://openai.com/index/introducing-gpt-6-3-astra/ • OpenAI Codex: https://openai.com/codex/ • Google Gemini 4 Neon: https://aistudio.google.com/docs/models/gemini-4-neon • Vercel Sandbox: https://vercel.com/docs/sandbox • Devin (Cognition): https://devin.ai/ Other references: • Small SF by Ari Dutilh (inspiration for Ninety North): https://smallsf.com/ • LOG OFF (Claire’s cozy ambient YouTube channel): https://www.youtube.com/@logoffstudios • Previous How I AI episode - I Hated GPT-6.2. GPT-6.3 Astra Changed My Mind.: https://www.youtube.com/watch?v=L5Hz5RimWWY • Previous How I AI episode - Gemini 4 Neon beat GPT-6.2 and Claude in my 25-task AI benchmark: https://www.youtube.com/watch?v=HnUtw3IWT3k • Previous How I AI episode - 5 AI video workflows I actually use: https://www.youtube.com/watch?v=7DID1W1d7Pc Where to find Claire Vo: ChatPRD: https://www.chatprd.ai/ Website: https://clairevo.com/ LinkedIn: https://www.linkedin.com/in/clairevo/ X: https://x.com/clairevo Production and marketing by https://penname.co/ . For inquiries about sponsoring the podcast, email jordan@penname.co.

</details>
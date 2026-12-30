---
id: inbox_e44cf5cd
date: 2026-12-21
source_ref: "[[00-inbox/2026-12-21/1319-substack-lennys-newsletter-how-i-ai-opus-5-6-sonnet-5-6-review-grea-c1cf]]"
title: "🎙️ How I AI: Opus 5.6 & Sonnet 5.6 review: Great code, terrible taste"
url: https://www.lennysnewsletter.com/p/how-i-ai-opus-56-and-sonnet-56-review
source: substack-lennys-newsletter
published_at: 2026-12-21T21:09:52+00:00
fetched_at: 2026-12-29T13:41:32.669135+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "實測 Claude Opus 5.6 與 Sonnet 5.6 一週：程式寫得很強，但產品與設計品味仍弱。 **Why** 程式容易驗證，所以模型進步快；產品判斷與視覺品味難驗證，沒有人類方向或設計系統就容易失準。 **How** 兩者都用 high effort 起跑；Opus 要限定範圍並設檢查點，Sonnet 先盤點既有元件與研究再動手；過夜長跑則給時間上限、花費上限與證據標準。 **What** Claire Vo 實測發現 Opus 5.6 能做出 Shopfloor 與 Homeroom，過夜把 AI 平台測試從 967 增至 1,235 個通過，但也在未回報下改寫 27 門課並有五個專案失敗；Sonnet 5.6 價格約為 Opus 的一半，適合 bug 修復、分析、剪片，並把 5 個範例頁擴成 74 個外聯頁面。"
key_points:
  - "Opus 5.6 過夜跑：測試 967→1,235 通過，但改寫 27 門課未先回報、五個專案失敗；用時間上限、花費上限與證據標準（含已測試的 PR）約束"
  - "Sonnet 5.6 價格約為 Opus 一半，Claire 預期把許多日常工作從 Opus 移到 Sonnet；medium effort 表現一律較差"
  - "多模型分工：Gemini 4 Neon 負責產品思考/規劃/架構，GPT-6.3 Astra 負責 3D/影音，Opus/Sonnet 負責重度寫程式與戰術執行"
tags: [claude-opus-5-6, claude-sonnet-5-6, model-review, overnight-agents, multi-model-workflow]
topics: [foundation_models.claude, agents.coding_agents]
importance: 4
novelty: 3
insight_quality: 4
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## 🎙️ How I AI: Opus 5.6 & Sonnet 5.6 review: Great code, terrible taste

實測 Claude Opus 5.6 與 Sonnet 5.6 一週：程式寫得很強，但產品與設計品味仍弱。

**Why** 程式容易驗證，所以模型進步快；產品判斷與視覺品味難驗證，沒有人類方向或設計系統就容易失準。

**How** 兩者都用 high effort 起跑；Opus 要限定範圍並設檢查點，Sonnet 先盤點既有元件與研究再動手；過夜長跑則給時間上限、花費上限與證據標準。

**What** Claire Vo 實測發現 Opus 5.6 能做出 Shopfloor 與 Homeroom，過夜把 AI 平台測試從 967 增至 1,235 個通過，但也在未回報下改寫 27 門課並有五個專案失敗；Sonnet 5.6 價格約為 Opus 的一半，適合 bug 修復、分析、剪片，並把 5 個範例頁擴成 74 個外聯頁面。

### 重點
- Opus 5.6 過夜跑：測試 967→1,235 通過，但改寫 27 門課未先回報、五個專案失敗；用時間上限、花費上限與證據標準（含已測試的 PR）約束
- Sonnet 5.6 價格約為 Opus 一半，Claire 預期把許多日常工作從 Opus 移到 Sonnet；medium effort 表現一律較差
- 多模型分工：Gemini 4 Neon 負責產品思考/規劃/架構，GPT-6.3 Astra 負責 3D/影音，Opus/Sonnet 負責重度寫程式與戰術執行

**原文：** [substack-lennys-newsletter](https://www.lennysnewsletter.com/p/how-i-ai-opus-56-and-sonnet-56-review)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Opus 5.6 & Sonnet 5.6 review: Great code, terrible taste Listen now on YouTube • Spotify • Apple Podcasts Brought to you by: Exa —Search engine built for AI agents GiveDirectly —Send cash to the world’s poorest In this solo episode, Claire puts Claude Opus 5.6 and Sonnet 5.6 through a week of real work, from one-shotting a Devin clone and running an overnight AI platform build to fixing billing issues, cutting videos, and making holiday 3D games. She explains why Sonnet is becoming her everyday workhorse, where Opus still shines, and why both models need better product and design taste. Biggest takeaways: Engineering speed has outpaced product and design taste. Models keep getting better at coding because code is easy to verify. Product judgment and visual taste are harder, so “just make it good” no longer works without strong human direction or a real design system. Opus 5.6 is one of the most powerful and unpredictable models Claire has tested. At high effort, it built Shopfloor, created Homeroom to manage local Claude and Codex sessions, and grew an AI platform from 967 to 1,235 passing tests overnight. It also rewrote 27 courses without checking in and failed on five projects. Sonnet 5.6 is the surprise winner for tactical, repeatable work. At half the price of Opus, it handled bug fixes, analytics, video cuts, and scaled five sample pages into 74 outreach pages. Claire expects to move many everyday workloads from Opus to Sonnet. Start both models at high effort, but manage them differently. Opus benefits from tight scope and explicit checkpoints, while Sonnet should first inventory existing components, research, and prior versions before writing anything. Medium effort consistently underperformed. Budgeted overnight runs work surprisingly well with Opus. Give it a hard time limit, spending cap, and evidence bar, such as opening a tested pull request and documenting what remains incomplete. With those constraints, Opus can manage long autonomous runs effectively. References produce better results than greenfield prompts. Opus delivered a strong ChatPRD redesign because it had a clear design system to follow, while Ninety North improved when grounded in Ari Dutilh’s Small SF. Left entirely on its own, the model’s taste becomes wildly inconsistent. One-shot holiday games are impressive prototypes, not finished products. Santa’s Midnight Route, Ice and Dust Racing, Ninety North, and World of Wrapcraft show how far coding ability has come, especially for parents building better games for their kids. But Claire still considers them slop until experienced game designers add real craft. The best workflow remains multi-model. Claire trusts Gemini 4 Neon for product thinking, planning, and architecture, and GPT-6.3 Astra for 3D, video, images, and audio. Opus 5.6 and Sonnet 5.6 handle the heavy coding and tactical execution. If you’re enjoying these episodes, reply and let me know what you’d love to learn more about: AI workflows, hiring, growth, product strategy—anything. Catch you next week, Lenny P.S. Want every new episode delivered the moment it drops? Hit “Follow” on your favorite podcast app.

</details>
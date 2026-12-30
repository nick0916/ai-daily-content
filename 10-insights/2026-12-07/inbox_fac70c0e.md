---
id: inbox_fac70c0e
date: 2026-12-07
source_ref: "[[00-inbox/2026-12-07/0341-tomasz-tunguz-how-prices-change-with-user-sophisticati-f18a]]"
title: "How Prices Change with User Sophistication in AI"
url: https://tomtunguz.com/how-prices-change-with-user-sophistication-in-ai/
source: tomasz-tunguz
published_at: 2026-12-07T00:00:00+00:00
fetched_at: 2026-12-30T03:46:28.411159+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "AI 單價年年降，但 agent 吃的 token 更多，定價策略得跟著使用者成熟度改。 **Why** 推論價格每年降 5–10 倍，但 agent 式軟體消耗的 token 多出約 1,000 倍，降價追不上用量，毛利被侵蝕。 **How** 作者列出四種對策：吃下虧損換市占、按用量或成果計費、限制用量、用 harness（小模型加路由與快取）壓低成本，且可混搭。 **What** Replit 因自主 agent 毛利從 36% 掉到 -14%，後改為依工作量計費；Harvey 因 token 暴增 20 倍使毛利從 50% 掉到 -50%，靠路由、快取、減少步驟與自訂開源模型在 9 月回正。UC Berkeley 研究指出適當的 harness 可降低 71% 交付成本，且品質無顯著差異。"
key_points:
  - "推論價格年降 5–10 倍，agent 式使用的 token 消耗卻高出約 1,000 倍，單次執行差異可達 30 倍"
  - "四種對策：吃下虧損、按用量或成果計費（Replit 工作量計費、Sierra 按工單）、限制用量、用 harness 壓成本"
  - "Replit 毛利 36% → -14%；Harvey 毛利 50% → -50% 後透過路由、快取等回正；UC Berkeley 稱 harness 降成本 71%"
tags: [ai-pricing, gross-margin, agent-economics, harness, token-cost]
topics: [product_and_org.product, agents.coding_agents, engineering.inference]
importance: 3
novelty: 3
insight_quality: 4
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## How Prices Change with User Sophistication in AI

AI 單價年年降，但 agent 吃的 token 更多，定價策略得跟著使用者成熟度改。

**Why** 推論價格每年降 5–10 倍，但 agent 式軟體消耗的 token 多出約 1,000 倍，降價追不上用量，毛利被侵蝕。

**How** 作者列出四種對策：吃下虧損換市占、按用量或成果計費、限制用量、用 harness（小模型加路由與快取）壓低成本，且可混搭。

**What** Replit 因自主 agent 毛利從 36% 掉到 -14%，後改為依工作量計費；Harvey 因 token 暴增 20 倍使毛利從 50% 掉到 -50%，靠路由、快取、減少步驟與自訂開源模型在 9 月回正。UC Berkeley 研究指出適當的 harness 可降低 71% 交付成本，且品質無顯著差異。

### 重點
- 推論價格年降 5–10 倍，agent 式使用的 token 消耗卻高出約 1,000 倍，單次執行差異可達 30 倍
- 四種對策：吃下虧損、按用量或成果計費（Replit 工作量計費、Sierra 按工單）、限制用量、用 harness 壓成本
- Replit 毛利 36% → -14%；Harvey 毛利 50% → -50% 後透過路由、快取等回正；UC Berkeley 稱 harness 降成本 71%

**原文：** [tomasz-tunguz](https://tomtunguz.com/how-prices-change-with-user-sophistication-in-ai/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Read on tomtunguz.com → Inference prices fall 5x to 10x a year, yet agentic software demands 1,000x more tokens. 1 , 2 
 Software buyers use AI in two ways : quick questions & autonomous agents. Q&A is simple, straightforward, & cheap. 
 Agentic use breaks the gross margin math. An agent plans, calls other agents, & manages tens to hundreds of conversations with other AIs at the same time. 2 Token prices fall fast, yet agent loops outpace the discount. 
 Every software team whose buyer has evolved to using agents must contemplate a key strategic decision with four options. 
 
 Eat the loss. Keep prices flat & burn cash for market share. Coding agents like Claude Code subsidize maxed-out individual plans 20-25x, betting power users convert their teams to enterprise contracts. Anthropic’s enterprise & API mix, plus lighter individual usage, keeps blended gross margins above 80% today. 3 This model can work. 
 Bill the buyer. Charge for usage or finished work, as Replit does with effort pricing & Sierra does per ticket in customer support. 4 , 5 After autonomous agents swung Replit’s gross margin from 36% to negative 14%, it shifted to effort-based billing. 4 Per-ticket pricing works while total cost stays below human support, though Sierra still loses money if a complex ticket burns more tokens than the resolution fee. 5 
 Cap the user. Limit the user to a certain amount of AI. This maintains margins & limits runaway token spend, yet it also haircuts revenue expansion in accounts & decreases the perceived value of the product. 
 Use a harness to cut cost. Wrap smaller or fine-tuned models in code, routing, & caches so tokens stay inside a flat seat price. 6 After a 20x token surge swung Harvey’s gross margin from 50% to negative 50%, routing, caching, fewer steps, a custom open model, & lab price cuts turned it positive again by September. 7 , 8 It keeps flat pricing intact, though it takes real engineering & domain tests to keep cheaper models sharp. 
 
 

 Often, businesses mix & match these strategies. They aren’t mutually exclusive. Anthropic subsidizes a free tier, optimizes that cost using Claude Code as a harness, & bills the enterprise at a high margin. 
 In other spaces, AI is bundled into the core product. Square includes Square AI at no extra fee because its payments take-rate absorbs light Q&A queries without breaking unit economics. 9 
 Each path fits a different business. Eating the loss works only if investors keep writing bigger checks, or enterprise conversions subsidize the tail. Billing the buyer works where markets already buy on meter or outcome, like infrastructure & support. 
 Quotas work when cramped users step up to rich enterprise contracts, as with Claude Code. 10 A harness is necessary when workflows repeat often enough to warrant building software around the model. 
 

 Inference gets cheaper every quarter, yet agents always outspend the discount. Companies that align pricing & harnesses with the buyer lifecycle capture the margin without punishing the user. 
 
 
 
 
 The Most Important Market in AI is the Middle ; Epoch AI tracks constant-capability inference prices falling 47% a quarter (12.7x per year) in 2023–2026 & cites Appenzeller’s 10x per year estimate for 2021–2024 : https://epoch.ai/publications/the-plunging-price-of-thought ↩︎ 
 
 
 Joel Seignior, The Price Fell. The Bill Didn’t. (October 2026), citing controlled agent-consumption benchmarks (arXiv 2604.22750) showing roughly 1,000x token consumption & up to 30x variance across runs. ↩︎ ↩︎ 
 
 
 SemiAnalysis estimates maxed-out AI coding subscriptions run 20x–70x cheaper than API token rates, while Anthropic’s S-1 disclosed an 85% H1 2026 blended gross margin ($16.3b revenue vs $2.4b cost of revenue) driven by enterprise & API mix : https://haseebq.com/the-rise-of-the-149-person-company/ ↩︎ 
 
 
 Sacra, Replit revenue, valuation & funding : gross margins fluctuated between 36% & negative 14% in 2025 after autonomous agent adoption before shifting to effort-based pricing ($0.06 simple runs to multiple dollars for complex tasks). ↩︎ ↩︎ 
 
 
 Customer support platforms such as Sierra price per resolved outcome, yet unit profitability still depends on keeping model spend below the resolution fee. ↩︎ ↩︎ 
 
 
 The Harness Margin Opportunity : UC Berkeley found the right harness cuts delivery cost 71% with no statistically significant quality gap. ↩︎ 
 
 
 Contrary Research, The Path Forward for Legal AI (October 2026) & Bloomberg (September 21, 2026) on Harvey’s 20x token jump, +50% to -50% gross margin swing, & September recovery via routing, caching, step cuts, & its Kimi K3-based Tenet model. ↩︎ 
 
 
 The Most Important Market in AI is the Middle : Anthropic & OpenAI both cut flagship pricing in September 2026 while open-weight models trade at an 86% discount to closed models. ↩︎ 
 
 
 Square, Introducing Square AI (February 10, 2026) : Square bundles conversational AI & its Squaremates seller agent into its core payments platform at no additional fee. ↩︎ 
 
 
 Anthropic, Plans & pricing : Claude Pro ($20/month) imposes 5-hour & weekly session pools that feed upgrades to Max ($100/month), Ultra ($200/month), Team Premium, & Enterprise metered seats. ↩︎

</details>
---
id: inbox_d863467a
date: 2026-12-22
source_ref: "[[00-inbox/2026-12-22/1319-tomasz-tunguz-what-comes-after-quadrillion-d5ae]]"
title: "What Comes After Quadrillion?"
url: https://tomtunguz.com/state-of-ai-2026-office-hours-recap/
source: tomasz-tunguz
published_at: 2026-12-22T00:00:00+00:00
fetched_at: 2026-12-29T13:48:10.608676+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "AI 的 token 用量暴增 25 倍、花費卻只增 9 倍，因為 agent 大量重複讀快取，下一波降價要靠專用小模型與開源模型。 **Why** 人一次問一題，agent 一連跑數十個 turn，token 量與成本的關係因此改變，理解這點才看得懂 2027 的成本走向。 **How** 快取讀取比標準輸入便宜 20 倍、比輸出便宜 30–50 倍，agent key 93% 的輸入 token 來自快取（人類 key 為 28%）；快取接近天花板後，降價轉向決策架構、專用模型，以及「前沿模型規劃＋開源模型執行」的組合。 **What** 這是 Tomasz Tunguz 對 OpenRouter 的 Peter Walker 在 Office Hours 分享的整理：OpenRouter 每週約 250 兆 tokens，即將到一千兆（quadrillion）；混合價格從 1 月 $0.88 降到 11 月 $0.17 / 百萬 token（快取 -33%、轉向開源 -28%、輸入偏重 -16%）。開源模型（如 DeepSeek V4.1 Flash）占 78% 的 token 量，Peter 預期 2027 用量再成長 25–50 倍，買家從「token maxing」轉向「ROI maxing」。"
key_points:
  - "OpenRouter 價格拆解：混合價 $0.88→$0.17 / 百萬 token（1 月→11 月），快取 -33%、開源模型 -28%、輸入偏重 -16%"
  - "開源模型占 78% token 量，Peter 預期達 90–95%，「開源拿走 token，閉源拿走花費」；11 月約 85% token 流向三個月內的新模型"
  - "2027 降本靠專用模型：TypeSafe 的 Jev 只處理是非／選擇題，內部測試省 30% token 花費；MagicPath 的 Juice 1 專注輸出完整 HTML"
tags: [openrouter, token-economics, prompt-caching, open-weights, agent-swarms]
topics: [engineering.inference, foundation_models.open_weights, product_and_org.adoption]
importance: 3
novelty: 3
insight_quality: 4
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## What Comes After Quadrillion?

AI 的 token 用量暴增 25 倍、花費卻只增 9 倍，因為 agent 大量重複讀快取，下一波降價要靠專用小模型與開源模型。

**Why** 人一次問一題，agent 一連跑數十個 turn，token 量與成本的關係因此改變，理解這點才看得懂 2027 的成本走向。

**How** 快取讀取比標準輸入便宜 20 倍、比輸出便宜 30–50 倍，agent key 93% 的輸入 token 來自快取（人類 key 為 28%）；快取接近天花板後，降價轉向決策架構、專用模型，以及「前沿模型規劃＋開源模型執行」的組合。

**What** 這是 Tomasz Tunguz 對 OpenRouter 的 Peter Walker 在 Office Hours 分享的整理：OpenRouter 每週約 250 兆 tokens，即將到一千兆（quadrillion）；混合價格從 1 月 $0.88 降到 11 月 $0.17 / 百萬 token（快取 -33%、轉向開源 -28%、輸入偏重 -16%）。開源模型（如 DeepSeek V4.1 Flash）占 78% 的 token 量，Peter 預期 2027 用量再成長 25–50 倍，買家從「token maxing」轉向「ROI maxing」。

### 重點
- OpenRouter 價格拆解：混合價 $0.88→$0.17 / 百萬 token（1 月→11 月），快取 -33%、開源模型 -28%、輸入偏重 -16%
- 開源模型占 78% token 量，Peter 預期達 90–95%，「開源拿走 token，閉源拿走花費」；11 月約 85% token 流向三個月內的新模型
- 2027 降本靠專用模型：TypeSafe 的 Jev 只處理是非／選擇題，內部測試省 30% token 花費；MagicPath 的 Juice 1 專注輸出完整 HTML

**原文：** [tomasz-tunguz](https://tomtunguz.com/state-of-ai-2026-office-hours-recap/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Read on tomtunguz.com → 
 
 

 

 
 “We’re doing 250 trillion tokens a week. We’ll do a quadrillion tokens a week very soon.” 
 
 That single shift explains why token volume jumped 25x while dollar spend grew only 9x. Humans type one question at a time ; agents run dozens of turns in a row. Each extra turn pushes more context into the prompt cache, which costs 20x less than standard input tokens & 30x to 50x less than output tokens. Agentic keys now read 93% of input tokens from cache, compared with 28% for human keys. 
 

 
 “About a third of the decline in the price of tokens is just caching getting much, much better, & agents using tokens that fall into the prompt cache as often as possible.” 
 
 Caching gains alone are unlikely to be the only driver lowering token costs next year. With agentic keys already past 90% cache hit rates, caching is approaching an asymptote. OpenRouter’s waterfall shows the blended price per million tokens fell from $0.88 to $0.17 between January & November, driven by caching (-33%), shifting to open-weight models (-28%), & an input-heavy mix (-16%). 
 

 With agents making millions of calls, a single giant model stops making economic sense. In 2027, further cost declines come from decision architecture & specialized models. TypeSafe’s Jev is a decision model that handles only yes-or-no & multiple-choice questions, burning tiny fractions of a frontier model’s cost (cutting token spend by 30% in our internal tests). MagicPath’s Juice 1 focuses solely on design & outputs complete HTML rather than prose. 
 The same math reshaped open versus closed weights. Open-weight models like DeepSeek V4.1 Flash now capture 78% of token volume, & teams pair a frontier orchestrator for planning with open-weight workers for execution. Peter sees open weights reaching 90% to 95% of token volume while closed models keep much of the spend. 
 

 
 “Open weight takes the tokens, closed weight takes the spend.” 
 
 Competition at the frontier also compressed model lifespans. Roughly 85% of OpenRouter’s November tokens went to models three months old or younger (30% under one month & 55% one to three months old), & Opus holding the top spend spot for roughly 75 days is now a record. Meanwhile, Google’s Gemini 4 lineup (Carbon, Argon, Neon, & Helium) pulled developers back in part because Neon writes clearly & concisely. OpenRouter uses it internally as a first drafter. 
 

 Looking ahead to 2027, Peter sees volume jumping another 25x to 50x, with wide variance bars. Two new curves drive the next surge : always-on voice interfaces like OpenAI’s Skydive & agent swarms tackling open-ended work, plus rising security traffic as companies defend every execution. At the same time, buyers move from 2026’s “token maxing” to ROI maxing : governance, observability, & proving every dollar earns a return. 
 
 “It’s another 25 to 50x, with high variance bars on either side.” 
 
 If Peter gets his wish, 2027 brings more specialized labs & more models blooming rather than one centralized winner. And if usage compounds another 25x, the answer to what comes after quadrillion is quintillion : 18 zeros, & an abbreviation problem. 
 
 “We’re going to have to start learning some new words, whatever’s after quadrillion, & figure out how to abbreviate them.” 
 
 Q is taken, Qu is a tie, & Qi sounds like a phone charger. 
 I’m grateful to Peter Walker for sharing his insights at Office Hours! 
 Watch Here : https://www.youtube.com/watch?v=5TWEZ2yPHvM

</details>
---
id: inbox_c6c2ca6b
date: 2027-01-02
source_ref: "[[00-inbox/2027-01-02/0327-substack-product-growth-masterclass-how-to-build-products-for-ai-f124]]"
title: "Masterclass: How to Build Products for AI Agents"
url: https://www.news.aakashg.com/p/build-products-for-ai-agents
source: substack-product-growth
published_at: 2027-01-02T02:40:19+00:00
fetched_at: 2027-01-02T03:30:48.126090+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "AI agent 正成為產品的主要使用者，先找出產品裡「薄」的使用情境，就知道該先為 agent 開放什麼。 **Why** 多數產品為人設計，但 agent 會假裝成人去操作，不會表明自己是 agent；使用者把不在乎介面的雜事交給 agent 處理。 **How** 以「使用情境」而非整個 App 區分 thick（是工作核心，例如工程師的 code editor）與 thin（進去做一點事就離開，例如核准一筆費用）；同一個 App 可同時有兩種情境，例如 Excel。 **What** Aakash Gupta 與 Microsoft EVP Charles Lamanna 的 podcast 加上他自己跑的近 400 次測試。TickerTrends 分析 433 筆使用者交給 Muse、Instinct、Grok Bot、Dots 的任務，前幾名是旅遊、購物、付帳單、外送；Cloudflare 數據顯示 agent 請求一年成長超過 1,700%。文中附 Claude prompt，請它列出產品前 8 大使用情境、判斷薄或厚，並建議先對 agent 開放哪一個（原文僅截取第一個問題，其餘四題未見）。"
key_points:
  - "用使用情境而非 App 來區分 thick / thin：薄情境是每月只花數小時、進出幾分鐘的任務，agent 最先出現在這裡"
  - "數據：TickerTrends 分析 433 筆 agent 任務，以旅遊、購物、付帳單、外送居多；Cloudflare 回報 agent 請求一年成長超過 1,700%"
  - "可直接套用的 prompt：請 Claude 列出產品前 8 大使用情境，標註誰在做、單次時長、每月累計時數（用分析資料，猜測需標明），再排序並挑出最先開放給 agent 的薄情境"
tags: [agent-experience, product-strategy, thin-vs-thick-use-cases, agent-traffic, microsoft]
topics: [product_and_org.product, agents.frameworks]
importance: 3
novelty: 3
insight_quality: 4
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## Masterclass: How to Build Products for AI Agents

AI agent 正成為產品的主要使用者，先找出產品裡「薄」的使用情境，就知道該先為 agent 開放什麼。

**Why** 多數產品為人設計，但 agent 會假裝成人去操作，不會表明自己是 agent；使用者把不在乎介面的雜事交給 agent 處理。

**How** 以「使用情境」而非整個 App 區分 thick（是工作核心，例如工程師的 code editor）與 thin（進去做一點事就離開，例如核准一筆費用）；同一個 App 可同時有兩種情境，例如 Excel。

**What** Aakash Gupta 與 Microsoft EVP Charles Lamanna 的 podcast 加上他自己跑的近 400 次測試。TickerTrends 分析 433 筆使用者交給 Muse、Instinct、Grok Bot、Dots 的任務，前幾名是旅遊、購物、付帳單、外送；Cloudflare 數據顯示 agent 請求一年成長超過 1,700%。文中附 Claude prompt，請它列出產品前 8 大使用情境、判斷薄或厚，並建議先對 agent 開放哪一個（原文僅截取第一個問題，其餘四題未見）。

### 重點
- 用使用情境而非 App 來區分 thick / thin：薄情境是每月只花數小時、進出幾分鐘的任務，agent 最先出現在這裡
- 數據：TickerTrends 分析 433 筆 agent 任務，以旅遊、購物、付帳單、外送居多；Cloudflare 回報 agent 請求一年成長超過 1,700%
- 可直接套用的 prompt：請 Claude 列出產品前 8 大使用情境，標註誰在做、單次時長、每月累計時數（用分析資料，猜測需標明），再排序並挑出最先開放給 agent 的薄情境

**原文：** [substack-product-growth](https://www.news.aakashg.com/p/build-products-for-ai-agents)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Find the full episode on YouTube , Spotify , or Apple Podcasts . Brought to you by: Amplitude - The market-leader in product analytics Product Faculty - Get $550 off their AI PM Cert. Code AAKASH550C7 Google Antigravity - Google's agentic development platform Customer.io - Send smarter messages using your product data Today's Episode Agents are becoming the primary users of products. Via Muse, people are having it book flights In Instinct, people are connecting their Gmail as the first step My Grok Bot takes over my computer and clicks around just like me They're not even telling the app or the site they're an agent. They're just acting like humans. The problem is, those apps were built for people, not agents. How do you build when your user isn't a person? That's today's episode. I brought in maybe one of the most knowledgeable people on the topic in the world: Charles Lamanna , EVP, who runs Copilot, Office, and Teams at Microsoft. And he is really passionate about this topic. Watch the full episode: YouTube | Apple | Spotify Today's Deep Dive Today's newsletter goes further than the podcast. Over the holidays, I've run almost 400 tests to see what helps an agent and what makes it leave. And in today's issue, I'll answer 5 important questions: Where are people sending agents? How do you know when one shows up? What can agents do, and where do they fail? How do you help an agent get the right answer? How do you get an agent to pick you, and come back? Subscribe now 1. Where Are People Sending Agents? This is perhaps the $1 million question you need to understand before we go any further. Where are AI agents actually showing up in your product? For that, we need to study people, and we need to study products. We need to learn what a thick versus thin use case is. Then we need to apply that to our product. Thick vs. thin use cases Think about the last expense you approved. You opened Ramp or Concur. It was a simple tab. Then you clicked, and you left. That was it. Would you miss it if you didn't have the ability to log into that app? Of course not. That app is what Charles Lamanna calls a "thin app." You go in, do a little work, then you leave. On the other hand, a "thick app" is an app that is at the center of your job. For instance, a code editor for a software engineer, or Excel for a financial analyst. Here's the thing. Most products that people work on, including probably yours, are a mix of both. Charles told me: "A given app may have thin and thick workflows." For instance, take Excel: Thick use case: a financial analyst working on a model Thin use case: you, splitting your expenses It's the same app both times. So forget about whether your app is thick or thin. Look at the use case: Thin use cases, you spend a few hours a month. Thick ones, you spend almost your entire working life. Agents are showing up in these thin use cases. The data backs it up. TickerTrends, which sells consumer data to investors, studied 433 jobs consumers gave Muse, Instinct, Grok Bot, and Dots. You guessed what was on top: Travel Shopping Paying bills Food delivery These are all thin use cases. You don't care at all about the app you're doing it in, so you hand this off to an agent. And these requests are growing fast. Per Cloudflare, agent requests are up more than 1,700% over the past year. Apply it to your product So you need to find the thin use cases in your product. And if you're struggling to identify them, or want a second read... Ask Claude: List the 8 use cases people come to [product] for most.

For each one, tell me:

- who does it
- how long one session takes
- how many hours a month one person spends on it

Use our analytics where you can. Mark every guess as a guess.

Then sort them. Thin means in and out in minutes. Thick means someone does their job there.

Last, tell me which thin one to open up to agents first, and what a person should still decide. For instance, here's what I got back for Linear: It correctly identifies the project management work that makes it a thick app: plan cycles and groom the backlog, as well as scope projects and shape the roadmap. Then it drops all the thin use cases: filing bugs, triaging, and four more. Run the prompt on your own product. Now you know what agents are taking over. Let's get into how to identify those agents, make the product work for them , and keep them coming back . 
 
 
 Read more

</details>
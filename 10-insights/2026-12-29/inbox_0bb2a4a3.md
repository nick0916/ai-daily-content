---
id: inbox_0bb2a4a3
date: 2026-12-29
source_ref: "[[00-inbox/2026-12-29/0341-substack-tanay-a-few-themes-for-2027-b808]]"
title: "A Few Themes for 2027"
url: https://www.tanayj.com/p/a-few-themes-for-2027
source: substack-tanay
published_at: 2026-12-29T22:21:29+00:00
fetched_at: 2026-12-30T03:45:26.801903+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "一位投資人預測 2027 年 AI 產業的七大趨勢，核心是 agent 成為軟體主要使用者。 **Why** 作者想判斷下一年資金與產品會往哪裡走，從 agent 商務、資安、媒體到科學發現。 **How** 以現有數據點外推，例如 Supabase 約 60%、Neon 逾 80% 的新資料庫由 agent 建立，Exa CEO 估計 agent 查詢量已與人類相當。 **What** Wing 合夥人 Tanay Jaipuria 提出七項預測：agentic commerce 成交量成長 10 倍以上但綜合抽成低於 2-3%；多數軟體以 agent 為主要使用者並透過 MCP 開放；資安成為繼 coding 之後的下一個大量 token 消耗者；AI 應用自建 evals、router 與 post-training；AI 影片大量出現（可能占 TikTok 使用者所見約 20%）；美國機器人公司達到 100 台以上實際部署；原文稱 2026 年前最受研究的 100 個數學開放問題 AI 已解約 40 個，預測 2027 年超過 75 個。"
key_points:
  - "Supabase 約 60%、Neon 逾 80% 的新資料庫由 agent 建立；Exa CEO 估計 agent 查詢量已約等於人類"
  - "預測 agentic commerce 達數十億美元 GMV（成長 10 倍以上），但綜合抽成 2027 年底前低於 2-3%"
  - "Harvey、Rogo 已自建 evals 並 post-train 模型；預測 2027 更多 AI 應用自建 router 與 post-training，部分到 2028 才做模型 post-train"
tags: [2027-predictions, agentic-commerce, mcp, cybersecurity, evals, robotics]
topics: [product_and_org.adoption, agents.mcp, engineering.evals]
importance: 3
novelty: 3
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## A Few Themes for 2027

一位投資人預測 2027 年 AI 產業的七大趨勢，核心是 agent 成為軟體主要使用者。

**Why** 作者想判斷下一年資金與產品會往哪裡走，從 agent 商務、資安、媒體到科學發現。

**How** 以現有數據點外推，例如 Supabase 約 60%、Neon 逾 80% 的新資料庫由 agent 建立，Exa CEO 估計 agent 查詢量已與人類相當。

**What** Wing 合夥人 Tanay Jaipuria 提出七項預測：agentic commerce 成交量成長 10 倍以上但綜合抽成低於 2-3%；多數軟體以 agent 為主要使用者並透過 MCP 開放；資安成為繼 coding 之後的下一個大量 token 消耗者；AI 應用自建 evals、router 與 post-training；AI 影片大量出現（可能占 TikTok 使用者所見約 20%）；美國機器人公司達到 100 台以上實際部署；原文稱 2026 年前最受研究的 100 個數學開放問題 AI 已解約 40 個，預測 2027 年超過 75 個。

### 重點
- Supabase 約 60%、Neon 逾 80% 的新資料庫由 agent 建立；Exa CEO 估計 agent 查詢量已約等於人類
- 預測 agentic commerce 達數十億美元 GMV（成長 10 倍以上），但綜合抽成 2027 年底前低於 2-3%
- Harvey、Rogo 已自建 evals 並 post-train 模型；預測 2027 更多 AI 應用自建 router 與 post-training，部分到 2028 才做模型 post-train

**原文：** [substack-tanay](https://www.tanayj.com/p/a-few-themes-for-2027)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

I’m Tanay Jaipuria, a partner at Wing and this is a weekly newsletter about the business of the technology industry. To receive Tanay’s Newsletter in your inbox, subscribe here for free: Subscribe now Hi friends, I hope everyone’s having a great end to the year. As we head into 2027, I wanted to share a few themes and areas I’m paying close attention to as we head into the next year, with some predictions interspersed in as well. Let’s dive in! I. Agentic commerce grows, but monetization lags There’s been a lot of excitement around agentic commerce, although actual volumes today are still small. I do think we see 10x+ growth in volumes next year to billions of dollars of GMV in transactions where agents actually transact on your behalf. But I think monetizing these transactions lags and proves harder than expected. Instinct has discussed getting 20-30% take rates on certain transactions such as hotels. However, I believe a lot of these agentic commerce transactions will be pretty “boring” transactions with relatively low take rates. Buying flights where take rates tend to be low, buying shoes from a brand you already buy from, re-ordering household essentials, recurring purchases on Instacart and DoorDash, etc. So my belief is that to the extent that personal agents monetize these transactions, blended take rates will be below 2-3% by the end of next year. And to get to 5%-15% over time they’ll need to do more work beyond being a buying assistant. That work may be potentially around ads, proving that demand is incremental, etc and may take longer to play out. II. Agents as the primary user of most software We’ve already seen various data points from companies like Supabase and Neon , where agents are spinning up ~60% and over 80% of new databases respectively. Even in search, Exa’s CEO estimates that agent queries are at this point about the same volume as human queries and expects them to vastly outpace human queries over the coming years. I expect most software and infrastructure going forward will be built with agents as the primary user, whether that’s infrastructure primitives built intentionally for agents or even traditional SaaS companies retooling their offerings to be headless / agent-first via MCPs. Many software vendors are already citing various MCP usage numbers on their earning calls, and even the ones who are hesitating to lose their control of the interface eventually give in this year and “power the agent”. III. Cybersecurity as the next big consumer of tokens Everyone’s been wondering what the next killer use case for AI after coding will be. I think given the plethora of cyberattacks as well as how good the models have gotten at cyber, it’s pretty clear that cyber is likely be the next big consumer of tokens. Every team will have to bake in continuous detection and remediation into their R&D process, and in doing so, run every new frontier model against their (even static) codebase to harden it. Interestingly, I think that there will be a massive increase in spend in the short term, and then it settles down as an ongoing “tax” as some percent of R&D budgets once it is fully integrated into the process. I also think the lines between coding and cyber token budgets will start to blur as continuous detection and remediation gets built into every R&D process. And so I’d expect the various coding agent and harness companies as well as the frontier labs of course to compete with the security incumbents and startups for these budgets. IV. AI apps own more of the intelligence loop We’ve seen a number of examples of companies like Rogo and Harvey that have launched their own custom evals and then gone a step further and post-trained models in part based on these evals. In some ways, they’ve partly needed to do this to make their gross margins work and go on the journey from negative to positive gross margins. In 2027, I expect many more companies to start owning their intelligence loop. For the ones furthest ahead, I’d expect them to train their own custom routers, post-train their own models and put a lot more emphasis on leveraging their traces and evals to get better at the specific tasks their users are doing. For ones that are not quite at scale yet, I still expect them to start taking evals much more seriously (with many publishing their evals and how various models fare on them publicly) and at minimum having routers and orchestration to route between model classes and model providers and potentially get to post-trained models in ‘28. V. An explosion in generative media I think we’ll see an explosion in the amount of AI-generated video in 2027, particularly in short-form content, marketing video and advertising. Part of this is just the video models themselves continuing to get better. But one thing I think is somewhat under-appreciated is how good the LLMs are getting at generating video through code, including animations, motion graphics, 3D scenes, etc. While the latter needs the very best models today and takes a long time to render (and is expensive), since it works in Claude and Codex out of the box, it will actually expose more people to video generation. And as quality and costs across both video generative models and these approaches improve, we’ll start to see an inflection in AI-generated video volumes. I won’t be surprised if something like 20% of what the typical TikTok user is consuming will be AI-generated or heavily AI created/edited. VI. Robot deployments start to take off I think we’ll see the first crop of US Robotics companies get to 100+ robots really deployed in production in 2027 on manipulation tasks. I’d expect to see these deployments in a variety of embodiments (arms, semi humanoids, humanoids) and across verticals such as manufacturing, logistics and commercial businesses (restaurants, laundromats, etc). On the intelligence side, I’d expect continued progress both in robotics foundation models and in how good the LLMs are getting as well. And while LLMs are showing a lot of promise and are already SOTA on a number of robotics benchmarks, I do think we’ll see these deployments in 2027 use specialized robot foundation models in addition to LLMs given the importance of speed and cost (as well as some having requirements to run on edge). VII. The year of invention and discovery We’ve already seen pretty remarkable progress in math. Of the 100 most-studied open problems in math coming into 2026, AI has solved ~40 of them. I think for the equivalent list in 2027, that number will be 75+. Perhaps more exciting, I think 2027 is the year we start to see AI play a much bigger role in invention and discovery in the physical world. I’ve written in the past about this idea of building real-world verifiers for AI in physical domains and many neolabs such as Periodic and Lila Sciences as well as Anthropic and OpenAI are clearly taking domains like chemistry, materials science and life sciences seriously. My expectation is that by the end of 2027, we’ll have some good proofpoints of new drugs / materials coming out of these processes and it will usher an age of invention and discovery. Closing Thoughts I’m excited to see what 2027 brings! What are you keeping an eye on this year? As always, I’d love to hear your thoughts, and if you’re building in any of the areas discussed above, feel free to email me at tanay at wing.vc.

</details>
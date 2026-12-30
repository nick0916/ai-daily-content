---
id: inbox_0a78ce3b
date: 2026-12-02
source_ref: "[[00-inbox/2026-12-02/1319-substack-engineers-codex-how-to-tokenmaxx-correctly-3b7e]]"
title: "How to tokenmaxx correctly"
url: https://read.engineerscodex.com/p/how-to-tokenmaxx-correctly
source: substack-engineers-codex
published_at: 2026-12-02T00:50:50+00:00
fetched_at: 2026-12-29T13:40:34.664084+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "把 token 花在執行與探索，把決策留給人。 **Why** token 排行榜容易流於鼓勵浪費，Meta 就因頂尖使用者產出拋棄式成果而關閉；真正的瓶頸已轉向人才能做的判斷。 **How** 用 agent 平行跑大量實驗與消融（ablation）來探索問題空間，用單元、整合與視覺測試端對端驗證，並要求每個實驗有假設、成功標準與記錄結果；agent 意見不一時以跑程式或基準測試決定，另一 100,000 token 不會改變決策時就停止。 **What** 作者團隊中一位新進工程師每週燒掉數百億 token（約為第二名的 20 倍），企業 agent 的 eval 從每月飽和變成每週飽和；文中引用 Karpathy autoresearch（約 700 次自動修改、找到約 20 個疊加改進，訓練時間由 2.02 降至 1.80 小時）與 BCG 研究（約 1,500 名工作者，重度 AI 監督使心力負擔增加 14%、資訊過載增加 19%）。"
key_points:
  - "原則：『平行化探索，序列化判斷』——不要把決策交給 agent，因為它缺乏你的脈絡與品味，且你仍需負責"
  - "驗證變便宜：用單元／整合／視覺測試、各版面截圖、模擬不同 persona 並錄影；但要小心 agent 寫出不檢查結果的冗長測試（OpenClaw 刪除約 40 萬行 agent 寫的測試而覆蓋率未變）"
  - "Eval 飽和速度由每月變每週後，難點變成『如何取得更難的 eval 集』與『到底該衡量什麼』"
tags: [tokenmaxxing, agentic-engineering, verification, experimentation, productivity]
topics: [agents.coding_agents, engineering.evals, product_and_org.adoption]
importance: 3
novelty: 4
insight_quality: 5
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## How to tokenmaxx correctly

把 token 花在執行與探索，把決策留給人。

**Why** token 排行榜容易流於鼓勵浪費，Meta 就因頂尖使用者產出拋棄式成果而關閉；真正的瓶頸已轉向人才能做的判斷。

**How** 用 agent 平行跑大量實驗與消融（ablation）來探索問題空間，用單元、整合與視覺測試端對端驗證，並要求每個實驗有假設、成功標準與記錄結果；agent 意見不一時以跑程式或基準測試決定，另一 100,000 token 不會改變決策時就停止。

**What** 作者團隊中一位新進工程師每週燒掉數百億 token（約為第二名的 20 倍），企業 agent 的 eval 從每月飽和變成每週飽和；文中引用 Karpathy autoresearch（約 700 次自動修改、找到約 20 個疊加改進，訓練時間由 2.02 降至 1.80 小時）與 BCG 研究（約 1,500 名工作者，重度 AI 監督使心力負擔增加 14%、資訊過載增加 19%）。

### 重點
- 原則：『平行化探索，序列化判斷』——不要把決策交給 agent，因為它缺乏你的脈絡與品味，且你仍需負責
- 驗證變便宜：用單元／整合／視覺測試、各版面截圖、模擬不同 persona 並錄影；但要小心 agent 寫出不檢查結果的冗長測試（OpenClaw 刪除約 40 萬行 agent 寫的測試而覆蓋率未變）
- Eval 飽和速度由每月變每週後，難點變成『如何取得更難的 eval 集』與『到底該衡量什麼』

**原文：** [substack-engineers-codex](https://read.engineerscodex.com/p/how-to-tokenmaxx-correctly)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Engineer’s Codex is a publication about real-world software engineering. Subscribe now We recently had an engineer join our team from another lab and within two weeks, he quickly grew to the top of our token leaderboard. Let’s call him G. We don’t incentivize using “more” tokens for no reason and the leaderboard exists just for fun. But he was burning over tens of billions of tokens a week, 20x more than the next person on the leaderboard. He was one of the most productive members on the team, constantly churning out good ideas, experiments, and results. After chatting with him on his workflows and his work, it became clear that a power user of a power tool must wield it correctly to get maximum results. (For reference, we were working on an enterprise agent.) His work produced step changes in quality upgrades to the enterprise agent. we went from saturating our evals monthly to saturating them weekly. I’ve written before about why token leaderboards go sideways . Meta even shut theirs down after engineers complained the top spenders were producing throwaway work. There is a way to tokenmaxx correctly. Spend tokens on execution and exploration. Keep decisions for yourself. You do not want tokens to be used for decision-making. You, as the human, need to be making decisions yourself! Agents lack your context and taste, you’re accountable for the call, and handing off decisions means you stop understanding your own system. Use AI for discovery and exploration Previously, we had to make a tradeoff. If we had 10 features we wanted to implement, we had to choose the best 2 and just test those. This is because we didn’t have time to properly design and polish and test all 10, we had to pick wisely since execution took time! Now, we can fully explore problem spaces. Agents allow us to prototype fast and explore problem spaces far and wide. We can actually collect all the data we need to make better decisions. As Instagram engineer Harris put it on X : “why choose the best 5 of the 10 projects when you can test all 10 and 3 more you didn’t think of before.” G would use AI to run ablations and tons of experiments to see what would improve numbers on evals. He would test ideas relentlessly, run agents in loops to figure out where losses came from and if they could be fixed, and he ran ablations on prompt changes, tool updates, and model changes constantly to fully understand interaction effects and other details. It’s the same pattern Andrej Karpathy showed with autoresearch , where an agent worked through roughly 700 changes autonomously and found about 20 additive wins that dropped training time from 2.02 to 1.80 hours. Parallelize exploration, serialize judgement. Execution is cheap, so verify To tokenmaxx correctly, don’t just stop using tokens for executing. Verify it fully, end-to-end. This means using unit tests, integration tests, and even visual tests. At Anthropic, the Claude Code team found that relatively few tokens go to actual implementation—most go to discovering unknowns, prototyping, mocking, and verification. As Addy Osmani wrote on their approach , “What was once expensive to verify (tests, benchmarks, specs, real end-to-end runs) is now cheap to request from an agent.” One of the features I built for our agent was a picture-in-picture computer use feature, where our agent(s) could use a computer end-to-end and users could watch if needed. For this feature, we can verify almost all of it autonomously: Add unit tests, UI tests, integration tests Verify using screenshots from every single layout (desktop, mobile, iPad, etc) Run through the UX of the feature from various simulated personas Have each persona be screen-recorded for both yourself and other verification agents to check the work of the main executor agent Have your agents stress-test the feature. Test interruptions, error states, navigation, and edge cases. (One caveat: agents love writing bloated tests that don’t actually check outcomes— OpenClaw deleted ~400k lines of agent-written tests without moving coverage.) More output isn’t more progress Your cognition is extremely valuable! Unlike agents, we don’t have unlimited cognition tokens in our head. A BCG study of nearly 1,500 workers found that heavy AI oversight drove 14% more mental effort and 19% more information overload, with productivity dropping once people juggled four or more tools. A few rules: Every experiment or discovery process needs a hypothesis, a success criterion, and a recorded result. Model consensus isn’t correctness. When agents disagree, settle it by running the code, benchmarking, or putting it in front of a user Know when to stop. If another 100,000 tokens won’t change your decision, stop. It’s really easy to keep running experiments or feature discovery for certain problems, but at some point, you must know when to put your time and energy elsewhere. -- Tokens made execution and exploration cheap, so the bottleneck moved to the things only a human can do: deciding what matters, what good looks like, and when to stop. For example, for us, when evals went from saturating monthly to weekly, the hard part went from “how do we improve the agent?” to “how do we even get harder eval sets?” and “what should we even be measuring?” Agentic engineering is like short-form content, it’s addicting because you often can just kick off a task and be satisfied with the result because none of the difficult execution work came from you. Simon Willison called it out too : “There’s an element of sort of gambling and addiction to how we’re using some of these tools.” Yet, it’s important to bring the discovery/execution mindset to your own work. Look at your own workflow. Where are you accepting the first answer? Where are you reviewing something an agent could have checked for you? Where are you not reviewing something deeply enough? Spend more tokens there, and keep the decisions for yourself.

</details>
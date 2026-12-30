---
id: inbox_f266f7e9
date: 2026-12-03
source_ref: "[[00-inbox/2026-12-03/0341-tomasz-tunguz-how-to-build-a-software-factory-428a]]"
title: "How to Build a Software Factory"
url: https://tomtunguz.com/dan-shiebler-office-hours-debrief/
source: tomasz-tunguz
published_at: 2026-12-03T00:00:00+00:00
fetched_at: 2026-12-30T03:46:28.414356+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "寫程式幾乎免費後，真正稀缺的是決定不做什麼，以及驗證做出來的東西。 **Why** 當建造成本趨近於零，瓶頸從工程產能轉為產品規格與精準度。 **How** 軟體工廠由三部分組成：貼近正式環境的測試環境、補測試漏網的 telemetry、單一 monorepo 加一條 pipeline（每天約部署六次）；500 錯誤可由 agent 自行查因、修補、測試並部署。PRD 用來拒絕需求，TDD 則因「建三次勝過想一次」而退位。 **What** Artemis Security 以不到 25 位工程師在 13 週內合併 72,000 個 PR（每人每週 220 個以上，最高者 250–300 個）。CTO Dan Shiebler 說他們每天收 10–25 個客戶需求，先由跨模型供應商的五個 agent 評估再交給 PM。數字皆出自他在 Office Hours 的說法。"
key_points:
  - "不到 25 位工程師 13 週合併 72,000 個 PR，每天約部署六次；以 PR 依測試類型打包來控制 CI 成本"
  - "工程師都變成架構師：優勢在於脈絡與質疑 agent 引入的依賴；PRD 是拒絕需求的工具"
  - "每天 10–25 個客戶需求由跨供應商的五個 agent 先評估；「建三次」勝過一次想清楚，勝出者把時間花在規格與驗證"
tags: [software-factory, agentic-engineering, prd, monorepo, artemis-security]
topics: [agents.coding_agents, product_and_org.adoption, engineering.architecture]
importance: 3
novelty: 3
insight_quality: 4
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## How to Build a Software Factory

寫程式幾乎免費後，真正稀缺的是決定不做什麼，以及驗證做出來的東西。

**Why** 當建造成本趨近於零，瓶頸從工程產能轉為產品規格與精準度。

**How** 軟體工廠由三部分組成：貼近正式環境的測試環境、補測試漏網的 telemetry、單一 monorepo 加一條 pipeline（每天約部署六次）；500 錯誤可由 agent 自行查因、修補、測試並部署。PRD 用來拒絕需求，TDD 則因「建三次勝過想一次」而退位。

**What** Artemis Security 以不到 25 位工程師在 13 週內合併 72,000 個 PR（每人每週 220 個以上，最高者 250–300 個）。CTO Dan Shiebler 說他們每天收 10–25 個客戶需求，先由跨模型供應商的五個 agent 評估再交給 PM。數字皆出自他在 Office Hours 的說法。

### 重點
- 不到 25 位工程師 13 週合併 72,000 個 PR，每天約部署六次；以 PR 依測試類型打包來控制 CI 成本
- 工程師都變成架構師：優勢在於脈絡與質疑 agent 引入的依賴；PRD 是拒絕需求的工具
- 每天 10–25 個客戶需求由跨供應商的五個 agent 先評估；「建三次」勝過一次想清楚，勝出者把時間花在規格與驗證

**原文：** [tomasz-tunguz](https://tomtunguz.com/dan-shiebler-office-hours-debrief/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Read on tomtunguz.com → Artemis merged 72,000 pull requests in thirteen weeks with fewer than 25 engineers. That is more than 220 per engineer per week, & the most productive of them run at 250 to 300. 1 A customer request arrives through a chat box inside the product & often ships to every customer the next day. 
 Dan Shiebler, Co-Founder & CTO at Artemis Security, joined Office Hours to explain how his team builds software at machine speed. 2 Here’s how he does it. 
 
 
 

 When building costs next to nothing, the scarce act is deciding what not to build. 
 
 “A lot of the problems that we face are not engineering throughput problems, but product specification and product precision problems.” 
 
 The factory has three parts: 
 
 Test environments that mimic production. 
 Telemetry that catches what the tests miss. 
 A single monorepo with one pipeline at about six deploys a day. 
 
 A 500 error can trigger an agent to root cause it, write the patch, test it, & deploy it before a person reads the log. The bill arrives at the pipeline. The Artemis team bundles pull requests by test type to hold down CI costs, which is the sort of problem a team shipping tens of thousands of pull requests a month has to solve. 
 Then the job changes. Dan ran the architect role at Abnormal Security, & he thinks everyone now holds it. 
 
 “All engineers are going to become architects.” 
 
 Architecture is a judgment job, & judgment is what is left when typing is free. The engineer’s edge over the agent is context & the habit of questioning a dependency the agent introduced without asking. 
 The PRD is the instrument of refusal. 
 
 “In many ways, I would say it’s the most important document, because you can build anything, and the PRD will say, We’re not going to build this, we are going to build this.” 
 
 A customer asks for a big red button on the home screen. What does a PRD do when an agent can build it by lunch? It says no. Artemis fields 10 to 25 such requests a day & evaluates each with five agents across different model providers before a product manager sees it. 
 The technical design document, the TDD, coordinated teams so they would not duplicate work. 
 
 “Build something three times, as opposed to trying to really, really think hard and make sure you build it right the first time.” 
 
 Dan calls the reason hidden information. You learn what you did not know by mapping it or by building it, & building is now the faster route. You still have to understand what comes back. The teams that win the next two years will spend their scarce hours on specification & verification. 
 I’m grateful to Dan for sharing his insights at Office Hours! 
 
 
 
 
 Office Hours with Dan Shiebler, December 1, 2026, 24:58. The 72,000 figure, the fewer than 25 engineers, the 250 to 300 per week for the most productive engineers, the six deploys a day, & the 10 to 25 daily requests are Dan’s numbers from the recording. ↩︎ 
 
 
 Dan Shiebler , Co-Founder & CTO, Artemis Security. ↩︎

</details>
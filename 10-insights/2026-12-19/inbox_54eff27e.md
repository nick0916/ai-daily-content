---
id: inbox_54eff27e
date: 2026-12-19
source_ref: "[[00-inbox/2026-12-19/1319-substack-product-growth-how-to-build-a-software-factory-as-a-pm-5181]]"
title: "How to Build a Software Factory as a PM"
url: https://www.news.aakashg.com/p/sentry-software-factory
source: substack-product-growth
published_at: 2026-12-19T06:30:09+00:00
fetched_at: 2026-12-29T13:43:21.390450+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "教 PM 用五個步驟搭建「軟體工廠」：從蒐集回饋到上線監控，再把監控結果回灌成下一輪需求。 **Why** 軟體工廠被視為「harnessed loops at scale」，最難的工作是決定要建哪些檢查、授權多少自主權，而這個判斷力正是 PM 擅長的；多數人做了原型與寫程式，卻忽略上線後的監控，只能等客戶抱怨。 **How** 五步循環：策略（用 /feedback-signals 彙整 45 天各管道回饋並對應策略指標）→ 優先排序（連結營收，例：2,000 張效能票 vs 34 張 SSO 票，但 SSO 牽涉 $2.4M ARR）→ 原型（產生 10+ 構想、建前幾名，用合成使用者 subagent 評分）→ 寫程式（Claude Code/Codex，CodeRabbit 審 PR，低風險自動合併）→ 監控（Sentry、Arize、PostHog/Amplitude、Tableau/Power BI 四類指標），再回到第 1 步。 **What** Aakash Gupta 的實作指南，並宣布付費方案附贈一年 Sentry（$360 額度）。範例中 Sentry 找出其網站自 9 月 4 日起存在、無人回報且測試漏掉的 bug；Exa 團隊每幾分鐘部署一次，由 coding agent 接手 Sentry issue 並開 PR 給人審。內文在中途被截斷，後半的案例細節未取得。"
key_points:
  - "五步循環：策略 → 優先排序 → 原型 → 程式 → 監控，監控異常再自動回到策略；監控分四類：營運（Sentry）、評估（Arize）、漏斗（PostHog/Amplitude）、商業（Tableau/Power BI）"
  - "優先排序要連結營收：2,000 張效能票 vs 34 張 SSO 票，SSO 有 $2.4M ARR 風險而優先；原型階段產出 10+ 構想、建前 4 個，由 3 個合成使用者 subagent 評分，勝出的是「48 小時通行證」"
  - "TinyFish 讓 CodeRabbit 依工程主管寫的「constitution」審每個 PR，低風險自動合併、高風險交給工程師；Exa 每幾分鐘部署、由 coding agent 接手 Sentry issue 開 PR 並經人審"
tags: [software-factory, pm-workflow, claude-code, sentry, agent-loop, coderabbit]
topics: [agents.coding_agents, product_and_org.product, engineering.evals]
importance: 3
novelty: 3
insight_quality: 4
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## How to Build a Software Factory as a PM

教 PM 用五個步驟搭建「軟體工廠」：從蒐集回饋到上線監控，再把監控結果回灌成下一輪需求。

**Why** 軟體工廠被視為「harnessed loops at scale」，最難的工作是決定要建哪些檢查、授權多少自主權，而這個判斷力正是 PM 擅長的；多數人做了原型與寫程式，卻忽略上線後的監控，只能等客戶抱怨。

**How** 五步循環：策略（用 /feedback-signals 彙整 45 天各管道回饋並對應策略指標）→ 優先排序（連結營收，例：2,000 張效能票 vs 34 張 SSO 票，但 SSO 牽涉 $2.4M ARR）→ 原型（產生 10+ 構想、建前幾名，用合成使用者 subagent 評分）→ 寫程式（Claude Code/Codex，CodeRabbit 審 PR，低風險自動合併）→ 監控（Sentry、Arize、PostHog/Amplitude、Tableau/Power BI 四類指標），再回到第 1 步。

**What** Aakash Gupta 的實作指南，並宣布付費方案附贈一年 Sentry（$360 額度）。範例中 Sentry 找出其網站自 9 月 4 日起存在、無人回報且測試漏掉的 bug；Exa 團隊每幾分鐘部署一次，由 coding agent 接手 Sentry issue 並開 PR 給人審。內文在中途被截斷，後半的案例細節未取得。

### 重點
- 五步循環：策略 → 優先排序 → 原型 → 程式 → 監控，監控異常再自動回到策略；監控分四類：營運（Sentry）、評估（Arize）、漏斗（PostHog/Amplitude）、商業（Tableau/Power BI）
- 優先排序要連結營收：2,000 張效能票 vs 34 張 SSO 票，SSO 有 $2.4M ARR 風險而優先；原型階段產出 10+ 構想、建前 4 個，由 3 個合成使用者 subagent 評分，勝出的是「48 小時通行證」
- TinyFish 讓 CodeRabbit 依工程主管寫的「constitution」審每個 PR，低風險自動合併、高風險交給工程師；Exa 每幾分鐘部署、由 coding agent 接手 Sentry issue 開 PR 並經人審

**原文：** [substack-product-growth](https://www.news.aakashg.com/p/sentry-software-factory)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Now that PMs are being asked to be builders , we all need to develop our own points of view on the latest building fads. There's no fad bigger than "software factory." Addy Osmani of Claude Code wrote about software factories in July and it got 1.5M views. He defined the software factory well: " Harnessed loops at scale." But should PMs even be building them, and how? That's today's deep dive. Plus, I'm announcing a free year of Sentry ($360 in credits) in my bundle , a critical tool to make all this work (more on that later). Today's Post I've built a software factory, studied the best out there, and built you a kit to build your own. Here's the deep dive: Why PMs should be running the factory The toolset for building a factory How to set up your first software factory Real life example of the factory in action Subscribe now 1. Why PMs should be running the factory In his piece on software factories, Addy rightly called out the most important piece: "Your hardest job now is knowing which checks to build and how much autonomy to delegate." Who is positioned well to exercise this judgment? PMs of course. There are two types of software factories, light and dark: Light factories have human in the loop. Dark factories completely outsource the judgment to agents. In either case, it's best to put the PM at the center. The PM either IS the judgment or ENCODES it. So even if your team plans on building a dark software factory, you may want to contribute to the judgment: what problems is it solving, what metrics is it optimizing? These are great areas for PMs to own. So let's build it. 2. The Toolset for Building a Factory I've been playing around with all the latest tools and have figured out this as an essential stack for building the factory: There's 5 key steps: We begin by collecting user feedback and aligning against business metrics to build our strategy Then we prioritize what areas to build in Then we prototype a solution, get feedback internally, and from real or synthetic users Then we code the thing with our tool of choice, often Claude Code or Codex . In this step we also use a code reviewer like CodeRabbit to make sure the PR is good Then we watch the live launch from operational, evals, and metrics POVs Then we go back to the beginning. If something we monitor fires an issue that aligns with our strategy, we get to prototyping, building, and monitoring again. Great Monitoring is Key If you've been vibe coding for a while, you're already running steps 3 and 4. But you probably overlook step 5 in your process. You find out about these bugs from an angry customer email, and then you just guess the root cause and hope the fix works. This needs to be part of the loop as well. You need to be able to quickly identify if something that was just shipped broke for a real person. Exa runs this loop at full speed. Their team deploys every few minutes , and coding agents pick up Sentry issues and open pull requests that are reviewed by a human. Here's what they said: "We're moving towards a system where Sentry pushes errors and we fix them autonomously." 3. How to set up your first software factory I've been building these factories for the last 6 months. Let's go deep on each of our 5 steps to build your first solid one. Step 1 - Strategy So what we're trying to accomplish here is to set and then stick to a great strategy . To do this, we can make our PM , team , or company OS the center of gravity. Basically, what we want to do is pull in all the live signals from our customers to get a list of initiatives: You want to, ideally, pull in every customer touchpoint. That's what makes this powerful: Social signals, from X and Reddit (common for complaints) to G2 and Capterra (great for B2B) to sites like Trustpilot Support channels like our support chat and email inbox In-app feedback like our feedback button and surveys Sales and support call recordings from Zendesk or Gong (or the tool we use) You can use a customer intelligence tool like Enterpret . Here's Claude Code running that using /feedback-signals from the OSes : Here's what's going on under the hood. It's reading the strategy first, so the themes it suggests come back tagged to goals. The list is aligned to your strategy before you even rank. /feedback-signals SKILL.md + a playbook per channel in references/

1. Read context-library/strategy.md: the metric, the guardrails, what's out this quarter.

2. Pull the last 45 days from every source in sources.md:
 social (X, Reddit, G2, Capterra, Trustpilot), the support inbox and chat,
 the in-app button and surveys, call recordings (Gong, Zendesk).

3. Strip names, emails and order numbers at the source. Never write them down.

4. Cluster into themes. Count people, not messages. Drop vendor pitches and receipts.

5. Tag each theme to the metric or guardrail it moves, with the revenue behind it.

6. For the strongest theme, ask the Growth Podcast MCP how guests handled it
 and what each one measured.

7. Write signals/DATE.md and push the top themes to Linear or Airtable. You can even enable these with intelligence on what types of issues to work on from your company context and the Growth Podcast MCP, like I have above. Then you can put everything into Linear or Airtable tickets so they're trackable. Step 2 - Prioritize Now that we've got the list of initiatives that are aligned to our strategy, it's time to prioritize the work. Notice how we're basically agentifying the entire SDLC process we did normally. The point of this step is that we've gotten a list of things to work on. Now let's replicate the hard parts of the human job: taste and de-slopification. And so we can really build those types of skills into the prioritization prompt: Rank the initiatives from Step 1 by alignment to our strategy, potential business impact, and actual addressability via the product features alone. Ignore the effort required entirely.

Spawn sub-agents that specifically replicate the human taste we have tried to imbue in the product. All tickets are pulled from the system to a regular prioritization job. The job looks at which changes do and don't need human work (eg, bugs just get addressed). For feature improvements, it prioritizes the list. Then it can get human feedback from you, even stakeholder teams, for items where it needs it. One of the most valuable things to do here is to connect the feedback to actual metrics. I was advising a Series C B2B SaaS recently. We found 2,000 tickets about performance and 34 tickets about SSO. But then we lined them up against revenue: There was $2.4M ARR on the line for SSO , and so that's what we prioritized. You want your AI to make similarly strategic decisions. Step 3 - Prototype From there, we want to replicate the prototyping process. You can use a tool like Magic Patterns or bolt.new . These are great specialist tools . Or you can use Claude Code/GPT/Neon directly. The prompt is something like this: Read [Linear issue]. Investigate potential smart solutions.

Generate at least 10 different solution ideas with 2-3 different implementations each. Report all of them.

Then rank and prioritize the best 10. Build them. Then we want the AI to actually evaluate them. We have two options: Synthetic users Real humans, using a tool like User Interviews We can prompt the synthetic users something like this: Generate 3 user subagents with distinct likely user personas of the product.

Have them independently evaluate each prototype with thorough testing of edge cases.

Iterate on the prototypes after the first round of feedback, then grade the prototypes by each judge.

Decide which one is best. Here's the setup in action: What's happening in that GIF is it's taking my strongest signal from Step 1, which was members who paid but can't get in. Then it's come up with 14 ideas and built the top 4. Then 3 synthetic members actually clicked through every edge case and graded them. Ultimately, it was able to choose the Safety Net, which looks like this: It's a pretty cool design. It's a 48-hour pass while access catches up, so a paid member is never locked out. I probably wouldn't have thought of it myself, if I'm honest. It's the beauty of divergent prototyping and taste at speed , and we've now encoded it. The final step, once we've selected our prototype, is making it truly high fidelity. Here you can have it look at Mobbin to find other examples and finalize the design: Take the winning prototype to high fidelity in our design system.

First, look at Mobbin for 3 to 5 shipped apps that solve the same moment, and note what each one does well.

Then finalize the design: every state from the judges' tests, real copy, and the fixes they agreed on. Step 4 - Code Now we've got a locked-in, solid design, and it's time to hand it to the coding agent . This is where PM loops meet eng loops: Claude Code, Codex, some open model, your own harness, Gemini: whatever you're using works. It opens a PR , which will usually go to something like GitHub . The PR is reviewed by CodeRabbit or a Claude reviewer, then merged to main. Most factories add one more agent inside step 4. TinyFish's Shuhao Zhang told me how his team had CodeRabbit read every PR against a "constitution" that was written by their head of engineering. This way, the low risk PRs merge on their own and the high risk ones go to an engineer. It looks like this in my ship-to-production kit : If you're running a light factory, before you approve any agent's PR, just ask Claude Code to walk you through it: Explain this PR in plain English: what changed, what a member will see differently, and what could break.

List anything it touches in auth, billing or data, and the test that proves it works. Once a PR is merged, you ideally want it live without anyone babysitting a deploy. So you can hook the repo up to a deploy tool, something like Vercel. Then, every PR also gets a preview link you can click through before it merges. For critical fixes, you also want to stage the rollout: start at 1% of users then escalate over time. Step 5 - Watch You want metrics in each of four buckets: Operations: did it break? (Sentry) Evals: was the AI answer any good? ( Arize ) Funnel: did users get through? ( PostHog or Amplitude ) Business: did it move the number you care about? (Tableau or Power BI) Sentry is probably the one newest to you. Here's how it fits: One of the most important things you can do for your factory is then encode your taste of what metrics matter amongst all of that, or it will drift on things you don't care about. Sumit Chauhan, EVP of Microsoft Office, puts these three at the top for Excel's agent: You choose your own, then tell the factory to watch for drops in metrics, and auto-feed them into Step 1. Set up a regular (eg, weekly) job like this: Every Monday, pull last week's usage, retention and thumbs-down rate for [feature] from [PostHog or Amplitude].

Add the new or regressed issues from Sentry and the eval pass rate from Arize.

Flag anything that moved against [metric] and draft a Linear issue for each one. That then completes the loop for you! And the factory can work autonomously. Want to copy this setup? I've updated my PM , Team , and Company OS 's to build them for you. Become a founding member to get all three, plus a free year of Sentry ($360 in credits): Become a founding member 4. Real life example of the factory in action Now let me show you my own software factory. Earlier this month, in prep for this article, I added Sentry to my factory. It immediately found a bug in my bundle site that had been live since September 4th: No member had reported it to me. None of our dashboards flagged it, either. That's because the page quietly fell back to another request and carried on. My tests missed it. So I set the factory on it. Here's what it did: First, it investigated. It ran Sentry on a copy of the bundle, signed in as a test member, and tried to claim a sold-out tool's code: It found that th

[... truncated for safety ...]

</details>
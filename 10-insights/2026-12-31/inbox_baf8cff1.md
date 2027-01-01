---
id: inbox_baf8cff1
date: 2026-12-31
source_ref: "[[00-inbox/2026-12-31/0647-lobsters-ai-performance-prompts-cc76]]"
title: "Performance Prompts"
url: https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html
source: lobsters-ai
published_at: 2026-12-31T12:47:31-06:00
fetched_at: 2027-01-01T06:53:51.537196+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Brendan Gregg 認為效能工程進入以 AI prompt、skills 與 agent 為核心的第三個時代。 **Why** AI 分析器的輸出聽起來很聰明，但準確與否需要量測，作者因此在數百個效能 lab 上做 grading 測試。 **How** 一條 prompt 要求抓取最近一小時的 CPU profile，列出 10 個可優化區域，依加速倍數排序並附取捨欄位，且排除他人正在處理或近期已修的項目；另一條 prompt 可接續做 canary 與統計測試再開 PR。 **What** 同事建立的 Performance Factory 24 小時運行找出回歸並提出修正，仍需人工核准；文中提到工程師每週可用此方式修數十個效能 bug。"
key_points:
  - "第一條 prompt 不寫程式，先輸出依加速倍數排序、含取捨欄位的優化表"
  - "加入「他人正在處理或近期已推送修正則排除」條款，避免重複修已修的問題"
  - "作者用數百個效能 lab 測試 AI 分析器，指出需要 grading，且測試比預期困難"
tags: [performance-engineering, ai-agents, prompt-engineering, auto-regression-fix, evals]
topics: [engineering.evals, agents.coding_agents]
importance: 3
novelty: 4
insight_quality: 4
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## Performance Prompts

Brendan Gregg 認為效能工程進入以 AI prompt、skills 與 agent 為核心的第三個時代。

**Why** AI 分析器的輸出聽起來很聰明，但準確與否需要量測，作者因此在數百個效能 lab 上做 grading 測試。

**How** 一條 prompt 要求抓取最近一小時的 CPU profile，列出 10 個可優化區域，依加速倍數排序並附取捨欄位，且排除他人正在處理或近期已修的項目；另一條 prompt 可接續做 canary 與統計測試再開 PR。

**What** 同事建立的 Performance Factory 24 小時運行找出回歸並提出修正，仍需人工核准；文中提到工程師每週可用此方式修數十個效能 bug。

### 重點
- 第一條 prompt 不寫程式，先輸出依加速倍數排序、含取捨欄位的優化表
- 加入「他人正在處理或近期已推送修正則排除」條款，避免重複修已修的問題
- 作者用數百個效能 lab 測試 AI 分析器，指出需要 grading，且測試比預期困難

**原文：** [lobsters-ai](https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Brendan Gregg's Blog

Performance Prompts

The Optimization Prompt

Performance engineers are now speedrunners

Software will heal

AI agents sound smart, but need grading

There's more in the talks

Brendan's site:

29 Dec 2026

We've entered a new performance engineering era, one focused on AI prompts, skills, and agents. This is the third era I've encountered after performance math (1960s-2000s) and performance tools (2000s-2020s). I recently gave a couple of talks about this, including some of my prompts for perforance analysis and optimization and a summary of AI performance engineering in 2026. The videos are below:

For USENIX SREconEU 2026 ( video , slides ), 46 minutes:

For Linux Plumbers 2026 ( video , slides ), 23 minutes:

(I mention a lot of engineer names in my Plumbers talk since they were at the venue, but I couldn't tell if they were in the room as it was packed. Steve [Ftrace] did walk in during the talk.)

"Collect a CPU profile for from for the last hour and find 10 areas that can be optimized. Don't write code yet, produce an enumerated table of optimizations and the expected speed up based on the CPU profile, sorted by speed up, and include a column for trade-offs/downsides. Search and don't include proposals if someone else is working on them or recently pushed a fix. Use subagents."

This is something I've been using in production. My colleagues use something similar, although some of their prompts are very long and wouldn't fit on a slide. Since we're all analyzing the same targets, I had to add the "if someone else" clause, otherwise it kept finding performance wins that a colleague had fixed hours ago, but the fix hadn't been deployed yet. Automating this performance engineering activity into a single prompt is pretty amazing.

You run the previous prompt and identify several optimizations with acceptable trade-offs, so you can now go straight to code, testing, and PRs, all automated (one prompt). Since that earlier prompt printed an enumerated list, I can just say "fix 2, 3, and 7 the usual way" and it knows how to spin up canary/staging/statistical tests, and then move on to the PRs if the results are ok. Staff can fix dozens of performance bugs this way every week. We're speedrunning part of our jobs.

Previously I'd spend maybe a week analyzing a problem, indentifing the root cause(s), exploring possible fixes, running tests and PoCs, and then I'd typically summarize it all for the responsible developer to fix. Teamwork. I keep doing what I'm best at (analysis), and they do what they're best at (fixing their own code). But in todays era, by the time I've figured out possible fixes, AI can takeover and do the tests and PRs itself. AI can also fix things immediately, in minutes, rather than the developer who may be slammed with work and not look at my request until next quarter.

While I can move faster with AI, so can developers, so there's more code being shipped every week that needs performance attention. I'm working harder than ever. To get ahead of the weekly new regressions, my colleagues (Okay Zed, Cyrus Forbes) have built a fully automated system that runs 24x7 to identify regressions and propose fixes. I mentioned it breifly in the talks, but there's now a blog post about it: Performance Factory . It still requires a human to approve changes, but the next challenge will be "closing the loop" and letting AI continually fix code all on its own. It's like software will heal.

We're going to see a lot more AI performance solutions in the years ahead
for auto-regression fixing, auto-tuning, and analysis
(I've talked about AI-based auto-tuning companies before).
AI analyzers in particular can produce output that sounds very clever, but is it accurate and thorough? Something I've realized is critical is to have a way to measure their effectiveness: they need "grading." I've tested different AI analyzers on hundreds of performance puzzles (labs) to see how many each can solve. It's been way harder than I thought it would be. But getting this right will mean we can measure which solutions are best, how much they improve as new models are adopted, and whether the solutions themselves regress as they are developed.

I just wanted to jot down some bits here. Joining an AI frointier lab to work in this new era has been demanding, as there's many new techniques to learn, with staff who move lightning fast, and in a world that's changing by the day. I hope these talks are useful anyway as my view of the performance prompts era in 2026. Maybe it's already in your past, or it's a taste of your future.

Click here for Disqus comments (ad supported).

You are welcome to comment here, but I've been meaning to switch comment systems one day and I don't know yet if I can preserve existing comments (I'll try to find a way).

Brendan's site:

29 Dec 2026 » Performance Prompts

07 Feb 2026 » Why I joined OpenAI

05 Dec 2025 » Leaving Intel

28 Nov 2025 » On "AI Brendans" or "Virtual Brendans"

22 Nov 2025 » Intel is listening, don't waste your shot

17 Nov 2025 » Third Stage Engineering

04 Aug 2025 » When to Hire a Computer Performance Engineering Team (2025) part 1 of 2

22 May 2025 » 3 Years of Extremely Remote Work

01 May 2025 » Doom GPU Flame Graphs

29 Oct 2024 » AI Flame Graphs

22 Jul 2024 » No More Blue Fridays

24 Mar 2024 » Linux Crisis Tools

17 Mar 2024 » The Return of the Frame Pointers

10 Mar 2024 » eBPF Documentary

28 Apr 2023 » eBPF Observability Tools Are Not Security Tools

01 Mar 2023 » USENIX SREcon APAC 2022: Computing Performance: What's on the Horizon

17 Feb 2023 » USENIX SREcon APAC 2023: CFP

02 May 2022 » Brendan@Intel.com

15 Apr 2022 » Netflix End of Series 1

09 Apr 2022 » TensorFlow Library Performance

29 Dec 2026 » Performance Prompts

07 Feb 2026 » Why I joined OpenAI

05 Dec 2025 » Leaving Intel

28 Nov 2025 » On "AI Brendans" or "Virtual Brendans"

22 Nov 2025 » Intel is listening, don't waste your shot

17 Nov 2025 » Third Stage Engineering

04 Aug 2025 » When to Hire a Computer Performance Engineering Team (2025) part 1 of 2

22 May 2025 » 3 Years of Extremely Remote Work

01 May 2025 » Doom GPU Flame Graphs

29 Oct 2024 » AI Flame Graphs

22 Jul 2024 » No More Blue Fridays

24 Mar 2024 » Linux Crisis Tools

17 Mar 2024 » The Return of the Frame Pointers

10 Mar 2024 » eBPF Documentary

28 Apr 2023 » eBPF Observability Tools Are Not Security Tools

01 Mar 2023 » USENIX SREcon APAC 2022: Computing Performance: What's on the Horizon

17 Feb 2023 » USENIX SREcon APAC 2023: CFP

02 May 2022 » Brendan@Intel.com

15 Apr 2022 » Netflix End of Series 1

09 Apr 2022 » TensorFlow Library Performance

</details>
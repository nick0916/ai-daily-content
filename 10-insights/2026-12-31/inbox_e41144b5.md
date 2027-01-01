---
id: inbox_e41144b5
date: 2026-12-31
source_ref: "[[00-inbox/2026-12-31/0646-substack-product-compass-the-ultimate-guide-to-effort-levels-c327]]"
title: "The Ultimate Guide to Effort Levels"
url: https://www.productcompass.pm/p/claude-effort-levels
source: substack-product-compass
published_at: 2026-12-31T14:25:08+00:00
fetched_at: 2027-01-01T06:50:22.765653+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "實測多個模型在不同 effort 等級的表現：一般範圍明確的任務用 high 就夠，特別複雜的工作才用 X-high。 **Why** 作者先前建議把 Opus 5.6 固定在 X-high，後來發現對範圍明確的任務並不正確，想找出成本與品質的最佳組合。 **How** 用 4 個模型跑 1,000 多次，包含 4 個專案中真實委派過的 10 個 build 與 10 個 review 任務，由 3 個模型擔任不知情的評審打分，另用 105 個植入真實 bug 的 Bug Hunt Bench 測複雜工作。 **What** 簡單任務（480 個答案全對）effort 幾乎無差；build 時 X-high 相對 high 無明顯增益卻多約 40% 成本。Review 時 Astra 與 Opus 各跑兩次分別找出 60%、72% 的嚴重 bug，兩者搭配（皆 high）達 80%。作者建議 build 與 review 分開 session，由 Opus 統籌、Astra 建置、Neon 做資安審查。（數據為作者自測，模型名稱沿用原文。）"
key_points:
  - "Build：Opus 與 Astra 在 high 分數幾乎相同，X-high 無明顯增益但多約 40% 成本；Astra 平均 13 分鐘、Opus 19 分鐘"
  - "Review：Astra（X-high）兩次找出 60% 嚴重 bug，Opus（high）兩次 72%，兩者搭配 80%；Astra 用 high 搭配 Opus 為 78%"
  - "複雜工作（如審查整個 repo）用 X-high；作者不看好 medium，Max 對 Opus 成本約為 X-high 的 6 倍"
tags: [effort-levels, multi-model, code-review, claude-opus, benchmark]
topics: [agents.coding_agents, foundation_models.claude, foundation_models.gpt]
importance: 3
novelty: 4
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## The Ultimate Guide to Effort Levels

實測多個模型在不同 effort 等級的表現：一般範圍明確的任務用 high 就夠，特別複雜的工作才用 X-high。

**Why** 作者先前建議把 Opus 5.6 固定在 X-high，後來發現對範圍明確的任務並不正確，想找出成本與品質的最佳組合。

**How** 用 4 個模型跑 1,000 多次，包含 4 個專案中真實委派過的 10 個 build 與 10 個 review 任務，由 3 個模型擔任不知情的評審打分，另用 105 個植入真實 bug 的 Bug Hunt Bench 測複雜工作。

**What** 簡單任務（480 個答案全對）effort 幾乎無差；build 時 X-high 相對 high 無明顯增益卻多約 40% 成本。Review 時 Astra 與 Opus 各跑兩次分別找出 60%、72% 的嚴重 bug，兩者搭配（皆 high）達 80%。作者建議 build 與 review 分開 session，由 Opus 統籌、Astra 建置、Neon 做資安審查。（數據為作者自測，模型名稱沿用原文。）

### 重點
- Build：Opus 與 Astra 在 high 分數幾乎相同，X-high 無明顯增益但多約 40% 成本；Astra 平均 13 分鐘、Opus 19 分鐘
- Review：Astra（X-high）兩次找出 60% 嚴重 bug，Opus（high）兩次 72%，兩者搭配 80%；Astra 用 high 搭配 Opus 為 78%
- 複雜工作（如審查整個 repo）用 X-high；作者不看好 medium，Max 對 Opus 成本約為 X-high 的 6 倍

**原文：** [substack-product-compass](https://www.productcompass.pm/p/claude-effort-levels)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Updated: January 1, 2027 Last week I covered how to work with Opus 5.6 and Sonnet 5.6 . I told you to set Opus 5.6 to X-high (Extra) and leave it there. Part of that advice was wrong. For scoped tasks, you should use high. I spent the last 5 days testing it: 4 models, over 1,000 runs, tokens worth about $3,900 at API prices ($2,000 for the runs and $1,900 for the judges). In this post: Low: the effort level that barely makes a difference High: the best effort level for scoped tasks X-high: the best effort level for extra complex work How to run multiple models together The best way for a PM to become a product builder 1. Low: The Effort Level That Barely Makes a Difference In the last post, I claimed that on simple tasks the effort level doesn’t matter much. That holds. I gave 10 simple tasks to Claude Opus 5.6, GPT-6.3 Astra, GPT-6.2 Sol and Gemini 4 Neon, 3 times on each effort level from low to X-high. All 480 answers were right, for almost the same cost: Models don’t think more when they don’t need to. Opus didn’t think at all here (no thinking tokens), even on X-high. So I don’t see a reason to use low. Subscribe now 2. High: The Best Effort Level for Scoped Tasks I wanted to understand which models perform best as builders and reviewers on real work. So I took tasks that I really delegated in the past, in 4 of my projects, and gave the same ones to different models: 10 builds: implement the scope. 10 reviews: find the bugs in a scope that a model had already implemented. Three judges scored the results: Claude Opus 5.6, GPT-6.3 Astra and Gemini 4 Neon. They also competed, but they didn’t know which model made what. The scores below are averages of the three. Here, I want to keep it concise. All the results, including how each judge scored the models, are on GitHub . 2.1 Builds The first surprise for me was that X-high gives no clear gain over high, for both Opus and Astra. And you pay about 40% more for it: Opus and Astra on high got almost the same score, and on a subscription they cost the same. The difference is time. Astra needs 13 minutes for an average build, and Opus needs 19: For me it’s clear: I give building to Astra on high. If you’re tight on budget, I’d try GPT-6.2 Sol on X-high, because it costs about 8 cents per build instead of 13. And if you have only one subscription, Claude, then give building to Opus 5.6 on high. This is how we scored the builds (210 runs, about 570 judge sessions): 2.2 Reviews In reviews, the best three are close to each other: Astra, Opus, and Neon. But Neon costs much more on a subscription. And GPT-6.2 Sol, which was good at building, found fewer serious bugs here: What I found most useful is what happens when you combine them. When you run Astra on X-high twice, it finds 60% of the serious bugs. Opus on high twice finds 72%. When you run Astra together with Opus on high, they find 80%: That’s why in the first round, I ask both of them to review the same code: Astra on X-high and Opus 5.6 on high. If you want to save, use Astra on high here too, because that pair finds 78%. Then Astra on high does the following iterations, until there are no serious bugs left. If you use only Claude, I’d use Opus 5.6 on high for everything, both building and reviewing. When it comes to time, a review with Astra or Opus on high or X-high takes 6 to 11 minutes. Neon on X-high needs 17: And this is how we scored the reviews (374 runs, about 250 judge sessions): Share 3. X-High: The Best Effort Level for Extra Complex Work A really complex work, like reviewing the entire repo is different. That’s where you should use X-high. I tested it with my Bug Hunt Bench . I put 105 real bugs back into two codebases, and I ask models to find and fix what they can. You can see how most models progress with the effort level: And I still don’t believe in medium. For simple tasks, you don’t benefit from it, because the model won’t think more than it needs to anyway. For real tasks in my projects, the quality was lower. For me, it’s either high or X-high. Max fixes a few more bugs, but with Opus it cost 6 times more than X-high. Subscribe now 4. How to Run Multiple Models Together This is how my agents collaborate. Opus manages the others and defines the scope, Astra builds, and both of them do the first review. Then Astra does the following iterations, and I use Neon for security reviews: You need to separate building and reviewing. A review is always a separate session with a fresh context. And Opus orchestrates because I trust it the most not to do anything dangerous. All you need for agents to collaborate is the free delegation skill . 5. The Best Way for a PM to Become a Product Builder You learn by building, not by taking interactive quizzes. And as a PM, you don’t have to code to do it. You need a process that takes you from an idea to a live product. In 2026, I built 4 live products with mine: AFK Pilot , AskOne , Staygreen and Inwitness . That process is in Product Engineering , my free collection of skills. You can install it yourself, or use AFK Pilot , which comes with those skills. AFK Pilot guides you through the entire product lifecycle, step by step . When you need an account, for example on GitHub or Supabase, the agent tells you where to sign up, and then it helps you set up the rest. It also knows how different agents can talk to each other, so you don’t have to configure anything. Right now, you can use it for knowledge work or coding. To build a product, choose Coding, without worktrees, and add the skills in Settings → General. It won’t overwhelm you with technical details: Here’s an example I made up, an app for restaurants. You bring your research, and Opus makes a proposal and asks you a question. You can answer on your computer or your phone: Then it tells you which accounts you need, and offers to set things up with you: In my opinion, for PMs it’s already easier to use than Claude Code or Claude Desktop , because it guides you through the process. I’m also working on a dedicated product mode, built specifically for product managers and builders. It will guide you even more, and it will be released soon. The desktop version is free for everyone . If you’re a paid subscriber, you also get a free one-year license to control it remotely without limits, which normally costs $60 a year. To get the license, create an account on afkpilot.com and write to contact@afkpilot.com from your subscription email. We add the licenses by hand, so it may take 1-2 days. You don’t need a card, and it doesn’t renew automatically. If you’re still a paid subscriber after a year, just write to us again. Share Subscribe now Full Results and References Builds: Reviews: To calculate the subscription costs, I used how much more usage each subscription gives you than the API: I recently retested OpenAI, because they declared that the subscription allowance for Astra has been increased. For Claude, I tested Opus 5.5, and I have no reason to think that the allowance changed for Opus 5.6. I don’t count the 2x usage that Anthropic offers until January 3. Every test requires me to burn through a significant portion of my real subscriptions. References: Claude Opus 5.6 and Sonnet 5.6: The Ultimate Guide for PMs My guide to Claude Desktop Product Engineering skills (from market research to the first paying users) All build and review runs on GitHub Thanks for Reading The Product Compass It’s amazing to learn and grow together. By the way, here are some other articles you might have recently missed: How to Become an AI PM in 2027: The Complete Guide From Cursor's First PM Agent Harness: How I Built My Own Claude Code, Step by Step Claude Agents in Your Product: The Ultimate Guide for PMs I Built a Product Swarm With Grok Bot. No Code. Proactive AI Agents: The Complete Guide From Cursor's First PM Consider upgrading your subscription for the full experience. Subscribe now Happy New Year, and have a great rest of the week, Paweł

</details>
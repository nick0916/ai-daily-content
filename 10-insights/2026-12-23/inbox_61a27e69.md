---
id: inbox_61a27e69
date: 2026-12-23
source_ref: "[[00-inbox/2026-12-23/1319-creator-economy-learn-95-of-claude-code-in-30-minutes-up-0065]]"
title: "Learn 95% of Claude Code in 30 Minutes (Updated for Opus 5.6)"
url: https://creatoreconomy.so/p/learn-95-of-claude-code-in-30-minutes
source: creator-economy
published_at: 2026-12-23T15:02:02+00:00
fetched_at: 2026-12-29T14:05:38.893548+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用一個協調者帶領多個工作 thread，讓 Claude Code 分工完成任務。 **Why** 同時處理多個對話串需要頻繁切換，既麻煩又容易失焦。 **How** 在 project 中設一個協調 thread 負責規劃與追蹤，並啟動工作 thread；事先定義完成標準讓 Claude 自行檢查，並用內建 prompt audit 工具刪除過時指令。 **What** 作者以 Claude Code 搭配 Opus 5.6 製作 Goodmark（孩子完成任務累積點數、兌換獎勵的 app）；35 個技巧中，免費內容只公開第一項，其餘 34 項限付費訂閱者閱讀。"
key_points:
  - "協調 thread 負責規劃、追蹤並回報進度，worker threads 負責執行"
  - "事先定義 done 的樣子，讓 Claude 自我檢查並迴圈直到接近目標"
  - "Opus 5.6 需要較少指令，可用 Claude Code 內建 prompt audit 工具精簡規則"
tags: [claude-code, opus-5-6, multi-agent, prompt-engineering, self-verification]
topics: [agents.coding_agents, foundation_models.claude]
importance: 3
novelty: 3
insight_quality: 4
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## Learn 95% of Claude Code in 30 Minutes (Updated for Opus 5.6)

用一個協調者帶領多個工作 thread，讓 Claude Code 分工完成任務。

**Why** 同時處理多個對話串需要頻繁切換，既麻煩又容易失焦。

**How** 在 project 中設一個協調 thread 負責規劃與追蹤，並啟動工作 thread；事先定義完成標準讓 Claude 自行檢查，並用內建 prompt audit 工具刪除過時指令。

**What** 作者以 Claude Code 搭配 Opus 5.6 製作 Goodmark（孩子完成任務累積點數、兌換獎勵的 app）；35 個技巧中，免費內容只公開第一項，其餘 34 項限付費訂閱者閱讀。

### 重點
- 協調 thread 負責規劃、追蹤並回報進度，worker threads 負責執行
- 事先定義 done 的樣子，讓 Claude 自我檢查並迴圈直到接近目標
- Opus 5.6 需要較少指令，可用 Claude Code 內建 prompt audit 工具精簡規則

**原文：** [creator-economy](https://creatoreconomy.so/p/learn-95-of-claude-code-in-30-minutes)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Upgrade to paid to unlock my Personal AI course with 25+ lessons, 18 AI skills, $600+ in AI tool credits, my private Slack community, and monthly live workshops. Get instant access Dear subscribers, Today, I’m sharing 35 tips to get the most out of Claude Code with the new Opus 5.6. I spent 10+ hours reading all the official Anthropic guides and how I use Claude Code today is drastically different from how I used it 6 months ago. Watch my 30-min course now or continue reading to learn how to run a team of agents, get Claude to check its own work, and trust it with long-running tasks. I think you’ll get a lot out of this course even if Claude Code isn’t your primary AI tool. (00:00) 3 themes and 35 tips to get the most out of Claude Code (02:39) Step 1: Set up a project to run a team of agents (06:28) Step 2: Research and design the app before you build (11:26) Step 3: Show Claude what good looks like, then let it loop (15:51) Step 4: Make Claude prove the app works end to end (24:17) Step 5: Automate tasks and turn lessons into skills (27:48) Recap of all 35 tips and my main takeaways I'm proud to partner with Riverside Riverside has four AI agents that help you create videos end to end. You can direct them to prep your recording, edit the episode, cut clips, and handle publishing, all in one place. Each agent learns how you like things done and gets better over time. Try Riverside agents now and use my code PETERYANG to get one month free. Get 1 Month Free 3 themes to rethink AI coding best practices After reading Anthropic’s latest guides for Claude Code and the new Opus 5.6, I think there are three broad themes in how AI coding has changed: Use projects to coordinate a team of agents. In a project, a coordinator thread plans the work and orchestrates worker threads to execute. Get Claude to verify its own work. Define upfront what done looks like so Claude can check its own work and loop until it gets close to what you want. Keep your instructions concise. New models like Opus 5.6 need fewer instructions, so use Claude Code’s built-in prompt audit tool to prune outdated rules. All 35 tips that we’ll cover in my full course In my video course , I covered all 35 tips below while building a real app for parents to track and reward kids for good behavior: Here’s a preview of the app. Kids can check off daily tasks to earn points and then spend them to redeem rewards and more. I built this because I wanted to encourage my kids to make their beds, read, and more. So far (🤞) the app seems to be doing its job! Ok, let’s get into how I built this app (I call it Goodmark) while covering all 35 tips: 1. Set up a project to run a team of agents Projects have changed how I use Claude Code the most, so let's start there. Use a project to coordinate your threads. Switching between lots of chat threads is a huge pain. A project gives you one coordinator agent that starts worker threads, keeps track of them, and reports back to you: Thanks for reading! The video is free but the remaining 34 written tips are for paid subscribers. Upgrade now to get the exact prompts I use to design, build, and test apps with Claude Code and Opus 5.6. 
 
 
 Read more

</details>
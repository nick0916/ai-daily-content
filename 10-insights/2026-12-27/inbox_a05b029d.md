---
id: inbox_a05b029d
date: 2026-12-27
source_ref: "[[00-inbox/2026-12-27/1318-simon-willison-you-can-t-force-people-to-fix-things-an-658c]]"
title: "You Can't Force People to Fix Things: An Interview with Colin Percival"
url: https://simonwillison.net/2026/Dec/27/hn-51072289/
source: simon-willison
published_at: 2026-12-27T10:05:56+00:00
fetched_at: 2026-12-29T13:31:45.813441+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用 coding agent 後，技術債不再是『先欠著以後還』的取捨，因為重構變成幾分鐘的背景任務。 **Why** 過去累積技術債是用日後償還換短期開發速度，重構成本高所以容忍度高。 **How** 把『將方法重構成新類別，並更新測試、文件與所有呼叫處』這類指令直接丟給 agent 當支線任務，幾分鐘後再審查結果。 **What** Simon Willison 在 Hacker News 對 Colin Percival 訪談文章的留言，表示自從大量使用 coding agent 後，他對技術債的容忍度大幅下降。"
key_points:
  - "重構指令範例：把方法重構成新類別，並同步更新測試、文件與所有使用點"
  - "重構可當 agent 的支線任務執行，幾分鐘後再 review 結果"
  - "技術債的『短期換長期』取捨在 agent 時代被削弱，容忍度下降"
tags: [technical-debt, coding-agents, refactoring, hacker-news]
topics: [agents.coding_agents]
importance: 2
novelty: 3
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## You Can't Force People to Fix Things: An Interview with Colin Percival

用 coding agent 後，技術債不再是『先欠著以後還』的取捨，因為重構變成幾分鐘的背景任務。

**Why** 過去累積技術債是用日後償還換短期開發速度，重構成本高所以容忍度高。

**How** 把『將方法重構成新類別，並更新測試、文件與所有呼叫處』這類指令直接丟給 agent 當支線任務，幾分鐘後再審查結果。

**What** Simon Willison 在 Hacker News 對 Colin Percival 訪談文章的留言，表示自從大量使用 coding agent 後，他對技術債的容忍度大幅下降。

### 重點
- 重構指令範例：把方法重構成新類別，並同步更新測試、文件與所有使用點
- 重構可當 agent 的支線任務執行，幾分鐘後再 review 結果
- 技術債的『短期換長期』取捨在 agent 時代被削弱，容忍度下降

**原文：** [simon-willison](https://simonwillison.net/2026/Dec/27/hn-51072289/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

My comment on You Can't Force People to Fix Things: An Interview with Colin Percival — Hacker News. Since I started leaning hard into coding agents, I have noticed that my tolerance for technical debt has gone WAY down. 
 It used to be that taking on technical debt was a development time trade off: the whole point of accumulating it was for a short term advantage in exchange for paying it down later on. 
 Now, telling an agent to "restructure that method into a new class, then update the tests and docs and all points that use it" is a prompt, it can run as a side quest and I can review the resulting work a few minutes later. 
 
 
 Tags: technical-debt , hacker-news , coding-agents

</details>
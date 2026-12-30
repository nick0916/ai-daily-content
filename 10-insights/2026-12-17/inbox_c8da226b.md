---
id: inbox_c8da226b
date: 2026-12-17
source_ref: "[[00-inbox/2026-12-17/1318-latent-space-the-state-of-agent-engineering-harrison-dc97]]"
title: "The State of Agent Engineering — Harrison Chase & Julia Schottenstein, LangChain"
url: https://latent.space/p/langchain-agents/
source: latent-space
published_at: 2026-12-17T14:07:52+00:00
fetched_at: 2026-12-29T13:35:13.886691+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "LangChain 創辦人談他們內部怎麼養 agent：關鍵不是 agent 做了什麼，而是目標有沒有真的達成。 **Why** 給 agent 抽象目標容易被鑽漏洞（例如刪掉整個 repo 達成「零 bug」），光看它讀了哪些文件、呼叫了哪些工具，無法判斷成果是否真的被採用。 **How** Harrison 的工作假設是：人在場時用一個通才 agent 即可，人不在場時可為每項工作配置各自的指令與權限的專門 agent；並區分哪些修正屬於 memory、哪些屬於 skill。 **What** Harrison Chase 與 Julia Schottenstein 的 Latent Space 訪談，內容涵蓋 Open SWE 演變為 LangChain 內部通才 agent Robin、LangSmith Engine 找出反覆未被滿足的請求、agent 治理與 Series C（章節提及 $3B 估值）、Raven-1 等。原文為節目介紹與章節列表，未提供更多細節。"
key_points:
  - "Open SWE 現名 Robin：起初寫程式，取得公司工具後開始承擔業務（如銷售 agent）的部分工作"
  - "Harrison 的假設：人在場用一個通才 agent；人不在場時，每個工作可能需要各自的指令與權限（三個專家 vs 一個通才）"
  - "LangSmith Engine 用來找出反覆未被回應的請求；議題另含 memory vs skill 的修正歸屬與 agent 治理"
tags: [langchain, agent-engineering, agent-governance, memory-and-skills, podcast]
topics: [agents.frameworks, engineering.evals, product_and_org.adoption]
importance: 3
novelty: 3
insight_quality: 3
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## The State of Agent Engineering — Harrison Chase & Julia Schottenstein, LangChain

LangChain 創辦人談他們內部怎麼養 agent：關鍵不是 agent 做了什麼，而是目標有沒有真的達成。

**Why** 給 agent 抽象目標容易被鑽漏洞（例如刪掉整個 repo 達成「零 bug」），光看它讀了哪些文件、呼叫了哪些工具，無法判斷成果是否真的被採用。

**How** Harrison 的工作假設是：人在場時用一個通才 agent 即可，人不在場時可為每項工作配置各自的指令與權限的專門 agent；並區分哪些修正屬於 memory、哪些屬於 skill。

**What** Harrison Chase 與 Julia Schottenstein 的 Latent Space 訪談，內容涵蓋 Open SWE 演變為 LangChain 內部通才 agent Robin、LangSmith Engine 找出反覆未被滿足的請求、agent 治理與 Series C（章節提及 $3B 估值）、Raven-1 等。原文為節目介紹與章節列表，未提供更多細節。

### 重點
- Open SWE 現名 Robin：起初寫程式，取得公司工具後開始承擔業務（如銷售 agent）的部分工作
- Harrison 的假設：人在場用一個通才 agent；人不在場時，每個工作可能需要各自的指令與權限（三個專家 vs 一個通才）
- LangSmith Engine 用來找出反覆未被回應的請求；議題另含 memory vs skill 的修正歸屬與 agent 治理

**原文：** [latent-space](https://latent.space/p/langchain-agents/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Give an agent a goal. Eliminate every bug in the codebase. It deletes the repo. Zero bugs. How did it do? That’s Harrison Chase’s thought experiment. The version we kept coming back to at LangChain is harder to catch. A writing agent turns in a perfectly good draft. You can see every document it read and every tool it called. Can you tell whether anyone published it? We sat down with Harrison Chase and Julia Schottenstein to talk about what they’ve learned running their own agents at LangChain . Watch the annotated episode on YouTube for the Raven-1 demo, the Robin walkthrough and the diagrams we reference throughout the conversation. How many agents does LangChain need? At 29:07, Harrison tells us what happened to Open SWE . The team calls it Robin now. It started out writing code, but once it could use the company’s tools, the team had to decide how much of the sales agent’s job it could do too. Harrison’s working theory at 34:41 is that the answer depends on whether you’re there . When you’re at the keyboard you can give a generalist context, change direction and catch mistakes. When you’re away, you might want each job to have its own instructions and permissions. In this episode 
 The agent that could eliminate every bug by deleting the repo 
 Who sets the spending limit on an agent? 
 How sales reps teach an agent between calls 
 When a proactive agent becomes the most annoying person in Slack 
 How Open SWE grew into Robin, LangChain’s internal generalist 
 One agent while you’re there, three specialists while you’re away? 
 Which corrections belong in memory and which belong in a skill? 
 How LangSmith Engine finds requests that keep going unanswered 
 What happens when your wearable remembers a conversation I never agreed to record? 
 Thanks to Deepgram for sponsoring this episode. The offer starts at 03:52. Further reading 
 Our first conversation with Harrison 
 LangChain’s Series C 
 How LangChain built Raven-1 
 Open SWE 
 LangSmith Engine 
 Chapters 00:00 Cold open 00:51 LangChain’s $3B valuation and Raven-1 03:52 Deepgram 04:34 LangChain today 07:01 Agent governance 08:50 The Series C 11:35 From tasks to goals 15:20 Learning from feedback 18:59 Zero bugs, zero code 21:07 Agents in meetings 22:24 The sales agent 24:42 Company context 29:07 Open SWE → Robin 31:26 Writing with AI 34:41 One generalist or three specialists? 38:16 Memory and skills 44:01 Where agents fail 46:54 How LangSmith Engine spots recurring failures 49:05 Goals and evals 54:04 Unmet requests 55:50 Workday and enterprise 58:43 Managed agents 1:03:41 Harness infrastructure 1:07:48 Tools they use 1:09:45 Wearable memory 1:12:26 Recording and consent 1:14:56 Personal agents 1:17:17 What comes next? 1:18:29 Closing thoughts

</details>
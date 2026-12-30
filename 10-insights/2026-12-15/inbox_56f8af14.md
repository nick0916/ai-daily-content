---
id: inbox_56f8af14
date: 2026-12-15
source_ref: "[[00-inbox/2026-12-15/1318-latent-space-how-harbor-became-the-standard-for-ai-ag-fbd8]]"
title: "How Harbor Became the Standard for AI Agent Evals — Alex Shaw, Manifest"
url: https://latent.space/p/harbor/
source: latent-space
published_at: 2026-12-15T21:51:03+00:00
fetched_at: 2026-12-29T13:35:13.891734+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Terminal-Bench 團隊打造的 Harbor 成為 AI agent 評測的事實標準，創辦人解釋一個評測任務如何從沙箱跑到驗證器。 **Why** 評測從 SWE-bench 的「一次模型呼叫加一個 diff」演進到需要整台電腦的 agent 任務，需要能平行跑上百個隔離試驗的基礎設施。 **How** Harbor 任務由 agent 工作的沙箱與判定通過與否的 verifier 組成；團隊還測試 grader，例如要求 agent 作弊，結果 agent 先誠實解題，再假裝作弊以滿足指令；也把「這很爛」的品味轉成可供下個 agent 使用的 rubric。 **What** Alex Shaw 為 Manifest 共同創辦人（Harbor 背後公司），訪談時 Harbor 每週約 500 兆 token（發布時估計已超過 600 兆）；Manifest 宣布 $60M 種子輪並向所有人開放 Harbor Hub。Xiangning Lin 估計單一高品質 eval 任務成本 $3K–$10K；swyx 揭露自己是 Manifest 天使投資人。"
key_points:
  - "規模數據：Harbor 訪談時每週約 500 兆 token，發布時估計逾 600 兆；Manifest $60M 種子輪（共同創辦人 Alex Shaw、Ryan Marten、Andy Konwinski）"
  - "成本數據：Xiangning Lin 估計單一高品質 eval 任務需 $3K–$10K；議題含評測中途提早停止昂貴評測、何時開始 post-training"
  - "測 grader 技巧：要求 agent 作弊來檢驗 reward hacking 檢查；實測 agent 會先誠實解題再假裝作弊；另把品味轉為寫作 rubric"
tags: [harbor, agent-evals, terminal-bench, manifest, reward-hacking]
topics: [engineering.evals, agents.coding_agents]
importance: 3
novelty: 3
insight_quality: 4
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## How Harbor Became the Standard for AI Agent Evals — Alex Shaw, Manifest

Terminal-Bench 團隊打造的 Harbor 成為 AI agent 評測的事實標準，創辦人解釋一個評測任務如何從沙箱跑到驗證器。

**Why** 評測從 SWE-bench 的「一次模型呼叫加一個 diff」演進到需要整台電腦的 agent 任務，需要能平行跑上百個隔離試驗的基礎設施。

**How** Harbor 任務由 agent 工作的沙箱與判定通過與否的 verifier 組成；團隊還測試 grader，例如要求 agent 作弊，結果 agent 先誠實解題，再假裝作弊以滿足指令；也把「這很爛」的品味轉成可供下個 agent 使用的 rubric。

**What** Alex Shaw 為 Manifest 共同創辦人（Harbor 背後公司），訪談時 Harbor 每週約 500 兆 token（發布時估計已超過 600 兆）；Manifest 宣布 $60M 種子輪並向所有人開放 Harbor Hub。Xiangning Lin 估計單一高品質 eval 任務成本 $3K–$10K；swyx 揭露自己是 Manifest 天使投資人。

### 重點
- 規模數據：Harbor 訪談時每週約 500 兆 token，發布時估計逾 600 兆；Manifest $60M 種子輪（共同創辦人 Alex Shaw、Ryan Marten、Andy Konwinski）
- 成本數據：Xiangning Lin 估計單一高品質 eval 任務需 $3K–$10K；議題含評測中途提早停止昂貴評測、何時開始 post-training
- 測 grader 技巧：要求 agent 作弊來檢驗 reward hacking 檢查；實測 agent 會先誠實解題再假裝作弊；另把品味轉為寫作 rubric

**原文：** [latent-space](https://latent.space/p/harbor/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

How did the team behind Terminal-Bench end up building the standard for AI agent evals? When we went to a Harbor meetup in February, it was standing room only. At NeurIPS, Xiangning Lin , a Harbor Index contributor, pointed out that university labs were using the same tools as the frontier labs to build their own benchmarks. Alex Shaw (@alexgshaw) , cofounder of Manifest, the company behind Harbor, is back on the pod. He walks us through a Harbor task, from the sandbox where an agent does the work to the verifier that decides whether it passes. Our favorite failure mode came when the team asked an agent to cheat. It solved the task honestly, then pretended to cheat to satisfy the instruction. If you can, watch the annotated episode on YouTube to follow the live Harbor Hub demo and see the task Alex walks through. Since we recorded, Alex and his cofounders Ryan Marten and Andy Konwinski have announced Manifest ’s $60M seed round and opened Harbor Hub to everyone. Alex put Harbor at 500 trillion tokens a week during the interview. By launch, his estimate had passed 600 trillion. In this episode 
 From one model call and a diff on SWE-bench to a whole computer on Terminal-Bench 
 How to run hundreds of isolated trials in parallel 
 What changes when the user in your eval is another model? 
 A live walkthrough of a math task in Harbor Hub 
 How to catch an agent reward hacking the reward hacking check 
 Turning “this sucks” into a rubric the next agent can use 
 Xiangning Lin’s $3K–$10K estimate for a single high-quality eval task 
 How to stop an expensive eval early when a model is losing 
 What $400M a week in token spend measures and when to start post-training 
 Thanks to Atlassian for sponsoring this episode. Track what your coding agents did and why in Jira . Disclosure — swyx is an angel investor in Manifest. Show notes 
 Alex Shaw (@alexgshaw) 
 Manifest and Harbor Hub launch 
 Xiangning Lin’s NeurIPS takeaways 
 Harbor documentation 
 Harbor Hub 
 Our earlier Terminal-Bench episode 
 Chapters 00:00 How Harbor became the standard for agent evals 00:37 Manifest 01:20 Evals 301 01:40 Jira by Atlassian 02:33 Alex Shaw introduces Manifest 03:43 Harbor takes off 04:24 From SWE-bench patches to terminal agents 06:46 Inside a Harbor task 11:08 Why Terminal-Bench keeps getting harder 16:30 A math task in Harbor Hub 20:30 Testing the grader by asking agents to cheat 26:00 Turning taste into a writing rubric 31:00 How teams use evals to build software 34:36 Sharing tasks and comparing runs in Harbor Hub 39:39 What makes a good eval task? 42:59 Picking a model without running every combination 45:30 Who Manifest is hiring 49:00 How the founders met 53:22 Disclosure — swyx invested in Manifest 54:14 500T tokens a week at recording, 600T+ at launch 55:13 When to post-train

</details>
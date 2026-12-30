---
id: inbox_09eea788
date: 2026-12-04
source_ref: "[[00-inbox/2026-12-04/0341-tomasz-tunguz-how-to-build-your-own-local-agent-204f]]"
title: "How to Build Your Own Local Agent"
url: https://tomtunguz.com/ninety-days-of-failed-experiments/
source: tomasz-tunguz
published_at: 2026-12-04T00:00:00+00:00
fetched_at: 2026-12-30T03:46:28.413474+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "在 Mac 上用五層控制系統把大部分 agent 工作交給本地模型。 **Why** 作者為了隱私與成本，想盡量在本地處理，但光換上新模型並不夠。 **How** 為本地模型建一套 harness，共五層：預檢（決定注入哪些記憶）、記憶（QMD 加夜間整理）、技能（agent 觀察工作並優化 playbook）、API（把固定模式改寫成確定性程式）、驗證（決策模型加硬性閘門攔截壞郵件、衝突行程等）。email 與任務固定走本地，重度研究與寫程式可升級到雲端。 **What** 作者在 128 GB Mac 上用 Ollama 跑本地模型；本地佔比從 0% 升到 71%，單次呼叫完成率從 43.0% 升到 82.3%，每任務呼叫數從 2.88 降到 1.26。文中也承認 82.9% 的分類器仍會漏掉約六分之一的郵件，且這是追蹤呼叫次數，並非受控 A/B 測試。"
key_points:
  - "harness 五層：預檢、記憶（QMD）、技能、API（固定模式轉確定性程式碼）、驗證（決策模型加硬性閘門）"
  - "本地佔比 0% → 71%；單次呼叫完成率 43.0% → 82.3%；每任務呼叫數 2.88 → 1.26（非受控 A/B）"
  - "email 與任務鎖定本地作為隱私邊界；以每日 evals、23 個已記錄的失誤、875 個 friction 事件監控品質"
tags: [local-agent, harness, ollama, qwen, privacy]
topics: [engineering.architecture, agents.frameworks, foundation_models.open_weights]
importance: 3
novelty: 3
insight_quality: 4
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## How to Build Your Own Local Agent

在 Mac 上用五層控制系統把大部分 agent 工作交給本地模型。

**Why** 作者為了隱私與成本，想盡量在本地處理，但光換上新模型並不夠。

**How** 為本地模型建一套 harness，共五層：預檢（決定注入哪些記憶）、記憶（QMD 加夜間整理）、技能（agent 觀察工作並優化 playbook）、API（把固定模式改寫成確定性程式）、驗證（決策模型加硬性閘門攔截壞郵件、衝突行程等）。email 與任務固定走本地，重度研究與寫程式可升級到雲端。

**What** 作者在 128 GB Mac 上用 Ollama 跑本地模型；本地佔比從 0% 升到 71%，單次呼叫完成率從 43.0% 升到 82.3%，每任務呼叫數從 2.88 降到 1.26。文中也承認 82.9% 的分類器仍會漏掉約六分之一的郵件，且這是追蹤呼叫次數，並非受控 A/B 測試。

### 重點
- harness 五層：預檢、記憶（QMD）、技能、API（固定模式轉確定性程式碼）、驗證（決策模型加硬性閘門）
- 本地佔比 0% → 71%；單次呼叫完成率 43.0% → 82.3%；每任務呼叫數 2.88 → 1.26（非受控 A/B）
- email 與任務鎖定本地作為隱私邊界；以每日 evals、23 個已記錄的失誤、875 個 friction 事件監控品質

**原文：** [tomasz-tunguz](https://tomtunguz.com/ninety-days-of-failed-experiments/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Read on tomtunguz.com → I have been running an AI agent locally on my Mac across email, calendar, CRM, & code. For both privacy & cost, I want to drive as much processing locally as possible. 
 It is not as straightforward as popping in a new model. Local models run 24/7 behind Ollama on a 128 GB Mac, & a single config flag lets us swap every agent from Qwen3.8-Flash-Next to Qwen4-35B. So that means I need to build a harness : a control system for a local model. The harness has five layers. 
 
 Pre-flight : every query goes through a pre-flight system, a knowledge base that looks at my goal for a task & decides what information should be injected into the agent’s memory. This manages the context window well. 
 Memory : the system needs long-term memory. I use QMD 1 to feed important context to the system. Overnight, an agent distills memories & draft edits to keep things fresh. 
 Skills : another agent watches the way I work each day & optimizes skills, the step-by-step playbooks for drafting email, manipulating a calendar, & generating ideas for blog posts. 
 APIs : smaller models sometimes make mistakes creating little programs on their own. An agent finds consistent patterns that can be rewritten as deterministic code so the system works well each time. 
 Validation : the output of the model is checked with a decision model to identify false positives, especially on writes, alongside hard-coded gates that block bad emails, conflicting calendar invites, & broken blog publishes. 
 
 

 Some routing is a hard privacy boundary rather than a guess : email & tasks stay locked to the local model so inbox data never leaves the Mac, while heavy research & coding can escalate. 
 

 Once Qwen3.8-Flash-Next arrived on October 25 & local routing rules went live on November 20, local share jumped from 0% to 71%. Single-call completion reached 82.3% as local notes fed context upfront & tasks stopped bouncing across cloud retries. 2 
 

 Calls per task fell from 2.88 in early October to 1.26 by early December. That tracks call count rather than a controlled cloud-plus-notes A/B test, so evaluation guards quality as volume moves local. 
 Local stacks are not free : an 82.9% classifier misses one in six emails, & the harness adds plumbing. Daily evals, 23 logged production misses, & our watchdog, tracking 875 friction events & 3 policy revisions, catch drift & feed weekly improvements. 
 A better local model opens the door ; the harness & watchdog around it are what move 71% of the work onto my Mac. 
 Next in this series : empowering your local agent with hybrid memory, & why 480 blinded tests proved you need both vector search & SQL. 
 
 
 
 
 QMD on GitHub : https://github.com/tobi/qmd ↩︎ 
 
 
 Charts label each AI call as an execution span in r2.db across 1,055 tasks. Single-call completion rose from 43.0% in Oct 1 to Nov 11 to 82.3% in Nov 26 to Dec 4 ; non-overlapping 95% confidence intervals tightened sixfold from ±0.55 to ±0.09, & task-level median fell from 2.0 to 1.0. ↩︎

</details>
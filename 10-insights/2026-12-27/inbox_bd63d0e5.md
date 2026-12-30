---
id: inbox_bd63d0e5
date: 2026-12-27
source_ref: "[[00-inbox/2026-12-27/1319-tomasz-tunguz-a-billion-tokens-in-a-backpack-e81f]]"
title: "A Billion Tokens in a Backpack"
url: https://tomtunguz.com/tokenmaxxing-local-first/
source: tomasz-tunguz
published_at: 2026-12-27T00:00:00+00:00
fetched_at: 2026-12-29T13:48:10.604349+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓雲端大模型只負責規劃，把大部分執行工作搬到自己的筆電上跑，省下雲端 token 費用。 **Why** 大量平行 agent 燒 token 很貴（作者 9 月單日 2.2b、4 月單日 250m 雲端 token），許多公司也開始限制工程師的算力額度。 **How** 由前沿雲端模型規劃，本地模型執行；同時裁剪長對話、把流程提煉成 skill、收緊 tool call（更嚴格的 schema 與更小的工具集）、強化本地系統（健康檢查、fail-closed timeout、context 上限），並換用更強的本地模型。 **What** 作者 12/26 本地處理 1.2b tokens，近 7 天 73% 的 token 在本地跑；每日 turns 下降 72%、每 turn token 下降 69%、雲端 token 下降 83%。同期本地 agent 開 506 個 PR、merge 457 個（90.3%），最高單日 122 個；迴歸分析顯示 compaction（40.6%）與載入 SKILL.md（34.4%）是效率提升的最大貢獻因素。"
key_points:
  - "近 7 天 73% token 在本地執行；12/26 本地 1,179.69m tokens（30,595 requests）、雲端 136.38m，本地占比 89.6%"
  - "雲端 token 日均從 9 月 1,134.5m 降到 12 月 192.7m（-83.0%）；turns/day 8,929→2,472、tokens/turn 203.6k→63.4k"
  - "OLS 分析 3,678 個 session：compaction 解釋 40.6%、skill 載入 34.4%、session 時長 22.6%、tool failure 21.9%；作者目標 GPU 使用率 80%（約每日 18 小時）"
tags: [local-inference, tokenmaxxing, cost-optimization, skills, coding-agents]
topics: [engineering.inference, agents.coding_agents, foundation_models.open_weights]
importance: 3
novelty: 3
insight_quality: 4
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## A Billion Tokens in a Backpack

讓雲端大模型只負責規劃，把大部分執行工作搬到自己的筆電上跑，省下雲端 token 費用。

**Why** 大量平行 agent 燒 token 很貴（作者 9 月單日 2.2b、4 月單日 250m 雲端 token），許多公司也開始限制工程師的算力額度。

**How** 由前沿雲端模型規劃，本地模型執行；同時裁剪長對話、把流程提煉成 skill、收緊 tool call（更嚴格的 schema 與更小的工具集）、強化本地系統（健康檢查、fail-closed timeout、context 上限），並換用更強的本地模型。

**What** 作者 12/26 本地處理 1.2b tokens，近 7 天 73% 的 token 在本地跑；每日 turns 下降 72%、每 turn token 下降 69%、雲端 token 下降 83%。同期本地 agent 開 506 個 PR、merge 457 個（90.3%），最高單日 122 個；迴歸分析顯示 compaction（40.6%）與載入 SKILL.md（34.4%）是效率提升的最大貢獻因素。

### 重點
- 近 7 天 73% token 在本地執行；12/26 本地 1,179.69m tokens（30,595 requests）、雲端 136.38m，本地占比 89.6%
- 雲端 token 日均從 9 月 1,134.5m 降到 12 月 192.7m（-83.0%）；turns/day 8,929→2,472、tokens/turn 203.6k→63.4k
- OLS 分析 3,678 個 session：compaction 解釋 40.6%、skill 載入 34.4%、session 時長 22.6%、tool failure 21.9%；作者目標 GPU 使用率 80%（約每日 18 小時）

**原文：** [tomasz-tunguz](https://tomtunguz.com/tokenmaxxing-local-first/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Read on tomtunguz.com → Tokenmaxxing is expensive. I discovered this on April 1 when I hit 250m cloud tokens in a day, 1 & then again in September when I hit 2.2b tokens in one day, 3.9x up from my previous max. 2 
 Since then I have pushed as much work locally as possible. On Dec 26, my local agents processed 1.2b tokens, more than 4.7x my entire tokenmaxxing day in April. Over the last 7 days, 73% of all my tokens have run locally. 3 4 
 

 My goal is 80% GPU utilization, which means my laptop should work without fail for about 18 hours each day. Then I am really getting my money’s worth. 
 The secret : trim long chats, boil processes into skills, 5 keep tool calls tight, 6 harden the local setup, 7 & run smarter models. 
 

 The efficiency gains are also real : turns per day (the number of steps to achieve a goal) fell 72%, tokens per turn fell 69%, & cloud tokens fell 83% even as merged PRs climbed to 457 over the last week. 8 
 Over the last 7 days, local agents opened 506 pull requests across 10 active repositories & merged 457 of them, averaging 72 a day & peaking at 122 on Dec 26. A 90.3% merge rate at that pace turns a single desk into a real shipping engine, clearing meaningful code changes while cloud spend keeps falling. 
 

 Compactions & skill distillation drive most of the gain. 9 
 

 A quick math check keeps that honest : an M5 Mac running flat out can work through roughly 8b tokens a day once you count cached prompt reads, not just new words written. 
 The setup is simple : a frontier cloud model plans the work, & local models run it. At night, bounded missions fix what broke, trim code, & scout new research while I sleep. 
 One of the key contributors has been the strength of recent releases in local models approaching frontier quality. 10 
 

 Many firms now cap engineer compute. 11 Moving work onto laptops trades cloud API bills for owned hardware, & adds control. 
 Maxxing used to need a data center ; now it fits in a messenger bag. 
 
 
 
 
 Tokenmaxxing (April 1, 2026) : burning 250m cloud tokens in a single day through parallel agent workflows. ↩︎ 
 
 
 Deduped September peaks : 2.14b on Sep 8; 2.06b on Sep 11. ↩︎ 
 
 
 Localmaxxing : shifting AI inference from the cloud onto local hardware. ↩︎ 
 
 
 Snapshot through Dec 26 + partial Dec 27. On Dec 26, the three-laptop fleet processed 1,179.69m local tokens across 30,595 requests (vs. 136.38m cloud tokens, 89.6% local share). ↩︎ 
 
 
 Teaching Local Models to Call Tools Like Claude : distilling large-model tool-calling behavior into a local 20b model using DSPy & GEPA prompt optimization. ↩︎ 
 
 
 Tighter tool-calling determinism : stricter schemas, explicit parameter checks, & smaller tool sets so local models hit the right call on the first try instead of burning retries. ↩︎ 
 
 
 Local system hardening : automatic health checks, fail-closed timeouts, bounded context caps, & clean queue recovery so overnight runs finish without human babysitting. ↩︎ 
 
 
 Turns per day fell 72.3% (8,929 to 2,472/day, deduped) & tokens per turn fell 68.8% (203.6k to 63.4k). Cloud token volume (monthly daily average, no invoice dollar series in logs) fell from 1,134.5m/day in Sep (34.03b across 30d) to 273.9m/day in Oct (-75.9%), 212.5m/day in Nov (-81.3%), & 192.7m/day in Dec 1 to 23 (-83.0%). One runaway cloud health-check session (766.8m cloud tokens across Dec 18 to 22; 565.6m in Dec 20 to 22) is excluded deterministically across all historical datasets & charts above. ↩︎ 
 
 
 OLS model across 3,678 sessions (Aug 21 to Dec 22, 2026) : compactions 40.6% (+12.9% unique), loading saved instruction playbooks ( SKILL.md reads) 34.4% (+8.5% unique), session duration 22.6% (+0.8% unique), tool failures 21.9% (+4.1% unique), unique tools 12.9% (+0.0% unique), tool retries 12.2% (+7.0% unique), & subagent session 0.2% (+0.0% unique). ↩︎ 
 
 
 On agentic & coding benchmarks : Qwen3.8-Flash-Next, Qwen4-35B-A3B, & NemoChonk-Nano-95B reach Opus 4.8-like levels. ↩︎ 
 
 
 For example, Apple is capping daily budgets, Meta is rolling out token allowances, & Accenture is enforcing limits. ↩︎

</details>
---
id: inbox_4c2f17bf
date: 2026-12-29
source_ref: "[[00-inbox/2026-12-29/0341-claude-mem-releases-v18-1-1-7132]]"
title: "v18.1.1"
url: https://github.com/thedotmack/claude-mem/releases/tag/v18.1.1
source: claude-mem-releases
published_at: 2026-12-29T15:04:59+00:00
fetched_at: 2026-12-30T03:48:42.899295+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "修正 Claude-Mem 18.1.0 在大型歷史下首次結束會話即計數全部舊回合、導致 worker 無回應的問題。 **Why** 18.1.0 讓大型歷史下的 worker 佔滿一個 CPU 核心並停止回應，每次重啟後都重演。 **How** 18.1.1 讓 worker 計數時仍保持回應，並大幅加快計數速度，計數過程不送資料給模型。 **What** 同版也修正隱私：匯入的 Claude Code 記憶與 GBrain 頁面，會先移除私人文字與 secrets 再截斷；另有搜尋與 Top of mind 等改善。"
key_points:
  - "18.1.0 首次會話結束即計數所有歷史回合，大型歷史下 worker 停止回應並佔用一個 CPU 核心（原文）"
  - "18.1.1 計數時 worker 保持回應，計數速度大幅提升，且不送資料給模型（#8455，針對 #8430）"
  - "匯入的 Claude Code 記憶與 GBrain 頁面先移除私人文字與 secrets，再截斷長度（#8402、#8403）"
tags: [claude-mem, performance, cpu, privacy, memory-import]
topics: [agents.coding_agents, security]
importance: 2
novelty: 2
insight_quality: 2
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## v18.1.1

修正 Claude-Mem 18.1.0 在大型歷史下首次結束會話即計數全部舊回合、導致 worker 無回應的問題。

**Why** 18.1.0 讓大型歷史下的 worker 佔滿一個 CPU 核心並停止回應，每次重啟後都重演。

**How** 18.1.1 讓 worker 計數時仍保持回應，並大幅加快計數速度，計數過程不送資料給模型。

**What** 同版也修正隱私：匯入的 Claude Code 記憶與 GBrain 頁面，會先移除私人文字與 secrets 再截斷；另有搜尋與 Top of mind 等改善。

### 重點
- 18.1.0 首次會話結束即計數所有歷史回合，大型歷史下 worker 停止回應並佔用一個 CPU 核心（原文）
- 18.1.1 計數時 worker 保持回應，計數速度大幅提升，且不送資料給模型（#8455，針對 #8430）
- 匯入的 Claude Code 記憶與 GBrain 頁面先移除私人文字與 secrets，再截斷長度（#8402、#8403）

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v18.1.1)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

The worker keeps answering with a large history 
 In 18.1.0, the first session to finish after a start made the worker count every past turn in one go. With a large history it stopped answering, used a full CPU core, and did the same again after each restart. 
 
 The worker now stays responsive while it counts , and the count itself is much faster. It still sends nothing to a model. 
 Thanks to @AlexanderKrum666 for a report precise enough to find it. ( #8455 , for #8430 ) 
 
 Privacy 
 
 Private text and secrets are stripped from imported Claude Code memories and from GBrain pages before they are cut to length. ( #8402 , #8403 , thanks @xqnode ) 
 More secrets are redacted in sync diagnostics and iMessage text. ( #8418 , #8419 , thanks @xqnode ) 
 
 Search and memory 
 
 Date-ordered search with a type filter no longer repeats results across pages. ( #8404 , thanks @liugedragon ) 
 A single Chinese character can be found in archived conversations. ( #8417 , thanks @liugedragon ) 
 Top of mind shows every match the model names, the same as cmem.ai. ( #8399 ) 
 Importing prompts without a matching local session is refused with an error. ( #8401 , thanks @liugedragon ) 
 
 Other fixes 
 
 The installer and doctor say when Claude-Mem has no login to write notes with. ( #8388 ) 
 Folder context is regenerated under the checkout's own project. ( #8408 , thanks @liugedragon ) 
 Pinning a decision suggests the newest checkout. ( #8398 , thanks @liugedragon ) 
 Rules match Next.js intercepting routes such as @modal/(.)photo . ( #8405 , thanks @Oscar-Williams ) 
 timeline-report and weekly-digests find the project name from a subdirectory. ( #8406 , thanks @Aman4563 ) 
 The gateway respects GEMINI_CLI_HOME , and puts back masked values when a model drops their braces in a plain JSON reply. ( #8415 , #8416 , thanks @Ethan-Wang-dev )

</details>
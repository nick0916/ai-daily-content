---
id: inbox_8c2543b3
date: 2026-12-26
source_ref: "[[00-inbox/2026-12-26/1319-claude-mem-releases-v17-20-9-5c8b]]"
title: "v17.20.9"
url: https://github.com/thedotmack/claude-mem/releases/tag/v17.20.9
source: claude-mem-releases
published_at: 2026-12-26T15:36:48+00:00
fetched_at: 2026-12-29T13:56:56.270474+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "大型資料庫下新 session 會卡在背景工作後面，本版修正查詢與快取排程。 **Why** 分支與 worktree 多時 worker 會滿載，新 session 遲遲無法啟動。 **How** 記憶存在性檢查改回走索引，新 session 排在背景快取重建之前，每分支只保留最新一個快取區塊。 **What** claude-mem v17.20.9 發布；Fly.io token 在儲存前遮蔽，Telemetry 預設不送 Tinybird，並新增 GMI Cloud 與 dory2-metal 兩個 OpenAI 相容 provider 預設。多 worktree 下每次存檔仍會重建區塊，#8154 仍開放。"
key_points:
  - "記憶存在性檢查改回走索引，避免在有 planner 統計後讀取整張表（#8155）；新 session 排在背景快取重建之前（#8164）"
  - "快取每分支只保留最新一份，避免超過 2,000 refs 的 repo 每分鐘累積最多 64 個區塊（#8176）"
  - "同一 repo 有多個活躍 worktree 時，每次存檔仍會重建每個 worktree 一個區塊，尚未解決（#8154 開放中）"
tags: [claude-mem, worker-performance, cache-management, release-notes]
topics: [agents.coding_agents, engineering.architecture]
importance: 2
novelty: 2
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## v17.20.9

大型資料庫下新 session 會卡在背景工作後面，本版修正查詢與快取排程。

**Why** 分支與 worktree 多時 worker 會滿載，新 session 遲遲無法啟動。

**How** 記憶存在性檢查改回走索引，新 session 排在背景快取重建之前，每分支只保留最新一個快取區塊。

**What** claude-mem v17.20.9 發布；Fly.io token 在儲存前遮蔽，Telemetry 預設不送 Tinybird，並新增 GMI Cloud 與 dory2-metal 兩個 OpenAI 相容 provider 預設。多 worktree 下每次存檔仍會重建區塊，#8154 仍開放。

### 重點
- 記憶存在性檢查改回走索引，避免在有 planner 統計後讀取整張表（#8155）；新 session 排在背景快取重建之前（#8164）
- 快取每分支只保留最新一份，避免超過 2,000 refs 的 repo 每分鐘累積最多 64 個區塊（#8176）
- 同一 repo 有多個活躍 worktree 時，每次存檔仍會重建每個 worktree 一個區塊，尚未解決（#8154 開放中）

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.9)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

New sessions no longer wait behind background work 
 On a large database with many branches and worktrees, the worker could sit at full CPU and new sessions could start without memory. @desmond-rai measured why in #8154 . This release fixes most of it: 
 
 Checking whether a project has any memory uses the index again. Once the database had planner statistics, that check read whole tables. ( #8155 by @0xArx ) 
 A new session goes ahead of background refreshes. It no longer waits behind several cached blocks being rebuilt. ( #8164 by @xinxuxin ) 
 Old commits no longer pile up in the cache. Every commit, and in repositories with more than 2,000 refs every minute, left another cached block, and each save rebuilt up to 64 of them. Only the newest one per branch is kept. ( #8176 ) 
 Still open: with many active worktrees of one repository, each save still rebuilds one block per worktree. #8154 stays open for that. 
 
 Failed observer requests are not paid for twice 
 
 When a provider bills a request but its answer is unusable, claude-mem no longer sends the same work again. ( #8149 by @ZedingZhang ) 
 Shortening several long fields at once no longer goes over the limit on paid retries. ( #8147 by @ZedingZhang ) 
 Recovering a turn uses the request from the app and session you picked, even when two apps share a session ID. ( #8145 by @wufei-png ) 
 Gap reports no longer miss work when two sessions reuse a tool ID, and they run faster. ( #8139 , #8160 by @wufei-png ) 
 
 Finding things 
 
 Searching for a file name also finds work that read or changed that file without mentioning it. ( #8152 by @tanmaythanvi ) 
 Paging through results by date no longer skips or repeats any when search by meaning is on. ( #8151 by @wufei-png , who also reported it in #8143 ) 
 Opening a session summary from search shows what was done, learned and left to do. ( #8159 by @junnhwan , who also reported it in #8158 ) 
 With branch-scoped memory on, the timeline no longer opens around a memory hidden on your branch. ( #8150 by @Wrestle7 ) 
 includeScores=true on the search API returns each result's distance, so you can pick a cutoff from real numbers. ( #8179 by @maxmad64bis ) 
 get_tool_uses shows JSON file contents exactly as stored. ( #8156 by @hyofeng ) 
 Repository trace gives the right line numbers for shortened code. ( #8168 by @liuyinchu ) 
 
 Starting and forking sessions 
 
 When a new session's memory has to be cut to fit, the latest handoff stays and older session titles go first. ( #8162 by @junnhwan , who also reported it in #8161 ) 
 A forked Codex session no longer saves its parent's history again, and its new work is saved under the right session. This needs Codex 0.152 or later. ( #8157 by @wufei-png ) 
 If your worker is managed on another machine or by a service manager, agents ask you to restart it instead of trying themselves. ( #8178 by @maxmad64bis ) 
 
 Privacy and Cloud Sync 
 
 Fly.io tokens are redacted before anything is saved. ( #8153 by @sameerkali ) 
 Switching Cloud Sync accounts and back keeps memories that were still waiting to upload. TeamBrain matches shared folders by their full repository name. ( #8080 by @ajsai47 , #8133 ) 
 Telemetry links an installation to one verified Cloud Sync account only. An optional copy of telemetry to Tinybird is off unless you enroll. ( #8140 , #8137 by @wiesenthal ) 
 
 Providers 
 
 New presets for the OpenAI-compatible provider: GMI Cloud ( #8167 by @puri-adityakumar ) and dory2-metal, which runs on your own Apple silicon Mac ( #8142 by @maralski ). 
 Named profiles can list their own fallbackModels . ( #8180 by @maxmad64bis ) 
 The Claude options in the viewer say which sign-in method is configured. ( #8144 by @wufei-png ) 
 
 My Work, the viewer and the iMessage app 
 
 Dates that don't exist, such as Feb 30, stay as written, and Find matches letters like İ and accents typed in different ways. ( #8165 , #8166 by @liugedragon ) 
 Untitled Windows sessions show the project folder, and importing review cards checks every original first. ( #8170 , #8171 by @wzxsdf ) 
 The log view reads files with Windows line endings. ( #8175 by @liugedragon ) 
 The iMessage Mac app explains why some people's names are missing and how to add them. ( #8134 , #8135 )

</details>
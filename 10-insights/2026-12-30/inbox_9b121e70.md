---
id: inbox_9b121e70
date: 2026-12-30
source_ref: "[[00-inbox/2026-12-30/0341-claude-mem-releases-v18-2-0-a0ee]]"
title: "v18.2.0"
url: https://github.com/thedotmack/claude-mem/releases/tag/v18.2.0
source: claude-mem-releases
published_at: 2026-12-30T03:31:33+00:00
fetched_at: 2026-12-30T03:48:42.897253+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Claude-Mem v18.2.0 修正更新中斷、筆記歸錯專案與隱私遮蔽等問題。 **Why** 原文指出更新時若 Claude Code 同時刷新其他外掛，Claude-Mem 會停在舊版；筆記也可能歸到錯誤的專案或分支。 **How** 睡眠時間不再計入更新等待，Windows 上 hook 會等待 worker 最多 1 秒（#8511）。 **What** 新增把 /me 故事的 film 分享到 my-space.ai 的選項（#8519）；observation_add 與 Postgres 記憶會移除 private tags 與 secrets（#8529）；Codex、OpenClaw、Cursor、Windsurf 等規則不再納入未合併分支的筆記。"
key_points:
  - "Mac 睡眠時的更新時間不再計入，且更新中若 Claude Code 刷新其他外掛，不再停在舊版（#8520 等，原文）"
  - "Windows 上 hook 等待 worker 最多 1 秒，忙碌電腦上遺漏的筆記減少（#8511，#8509 量測）"
  - "observation_add 與 Postgres 記憶會移除 private tags 與 secrets（#8529）"
tags: [claude-mem, claude-code, plugin-update, privacy, memory]
topics: [agents.coding_agents, security]
importance: 3
novelty: 2
insight_quality: 1
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## v18.2.0

Claude-Mem v18.2.0 修正更新中斷、筆記歸錯專案與隱私遮蔽等問題。

**Why** 原文指出更新時若 Claude Code 同時刷新其他外掛，Claude-Mem 會停在舊版；筆記也可能歸到錯誤的專案或分支。

**How** 睡眠時間不再計入更新等待，Windows 上 hook 會等待 worker 最多 1 秒（#8511）。

**What** 新增把 /me 故事的 film 分享到 my-space.ai 的選項（#8519）；observation_add 與 Postgres 記憶會移除 private tags 與 secrets（#8529）；Codex、OpenClaw、Cursor、Windsurf 等規則不再納入未合併分支的筆記。

### 重點
- Mac 睡眠時的更新時間不再計入，且更新中若 Claude Code 刷新其他外掛，不再停在舊版（#8520 等，原文）
- Windows 上 hook 等待 worker 最多 1 秒，忙碌電腦上遺漏的筆記減少（#8511，#8509 量測）
- observation_add 與 Postgres 記憶會移除 private tags 與 secrets（#8529）

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v18.2.0)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

More Macs finish updating 
 
 Updates carry on when Claude Code refreshes another plugin. Until now, a refresh in the middle of an update made Claude-Mem stop and stay on the old version. 
 A Mac that goes to sleep during an update gets its full time when it wakes. The time asleep no longer counts. ( #8520 ) 
 
 If your Mac stayed on an older version, it gets another try with 18.2.0. You don't have to do anything. 
 Send a story's film to my-space.ai 
 
 When you share a story from /me , you can watch its film there and choose whether it goes along. The switch starts on for "As it is" and off for "Cleaned", because names inside a film can't be taken out. ( #8519 ) 
 Longer films now stay under my-space.ai's 50 MB. 
 Thank you, Mr omi. The way these films tell a story is inspired by Claude Animated Shorts , a free skill by Mr omi (MIT license). 
 
 Fewer missed notes on Windows 
 
 The hook now waits up to a second for the worker on Windows, so busy PCs skip far fewer notes. ( #8511 , thanks @nanami7777777 , and @AlexanderKrum666 for measuring it in #8509 ) 
 
 Endless Mode in the wire gateway 
 
 After /rewind , the model sees the turn you kept, not the one you took back. ( #8524 , thanks @GGGODLIN ) 
 CLAUDE.md rules stay in the conversation when a running turn is folded. ( #8525 , thanks @GGGODLIN ) 
 
 Privacy 
 
 Private tags and secrets are removed from notes saved through the server's observation_add and its Postgres memories. ( #8529 , thanks @Ethan-Wang-dev ) 
 
 Notes stay in the right project and branch 
 
 Codex: when a session moves to another project, its corrections, summaries and repeated notes stay with the project they belong to. ( #8518 , #8483 , #8469 , thanks @JennyMa11 ) 
 OpenClaw: tool records stay in the agent's own project, and two separate "continue" messages count as two. ( #8496 , #8472 , thanks @JennyMa11 ) 
 OpenClaw: a blocked request no longer picks up the previous answer. ( #8489 , thanks @JennyMa11 ) 
 Hermes: remote sessions stay in the workspace they name. ( #8487 , thanks @JennyMa11 ) 
 Cursor, Grok Build and Windsurf rules, and folder CLAUDE.md files, leave out notes from branches you haven't merged. ( #8493 , thanks @JennyMa11 ; #8495 , thanks @ningy904-debug ) 
 A worktree made from a submodule keeps its own memory. ( #8500 , thanks @JennyMa11 ) 
 An MCP session goes back to its default folder when its project is removed. ( #8522 , thanks @Ethan-Wang-dev ) 
 
 Search and code reading 
 
 Quoted file names with spaces stay together, and % , _ and \ count when ranking titles that mix scripts. ( #8512 , thanks @WongTsunhei ; #8501 , thanks @liugedragon ) 
 Short numeric dates are read as timestamps, and long result lists format their times faster. ( #8477 , #8508 , thanks @liugedragon ) 
 Whole words are found next to Chinese or Japanese text, and the best match stays on top when two notes cite the same event. ( #8516 , #8507 , thanks @JennyMa11 ) 
 Swift, Kotlin and Scala functions that share a name are listed with their parameters. ( #8523 , thanks @GGGODLIN ) 
 TypeScript declarations that share a name with an interface are no longer dropped, and generic Go methods are found by their plain name. ( #8468 , thanks @Ethan-Wang-dev ; #8467 , thanks @liugedragon ) 
 Lookups keep working with ripgrep's column options. ( #8490 , thanks @liugedragon ) 
 
 Viewer and My Work 
 
 On phones, the project picker opens on screen. ( #8517 , thanks @liugedragon ) 
 The project picker keeps your highlighted project when the list refreshes, and sessions can be found by the name they show. ( #8502 , #8482 , thanks @liugedragon ) 
 Pasting #6809 finds that record only, not #68090 . ( #8492 , thanks @ramizwebti ) 
 Jumping to a day shows its first record, and the date range closes when you click outside it. ( #8474 , #8515 , thanks @liugedragon ) 
 The settings leave prompt goes away when you undo your last edit, copy messages match what you copied, and the context preview counts only real notes. ( #8491 , #8510 , #8494 , thanks @liugedragon ) 
 My Work keeps code in request titles as written, and "Show 10 more" moves to the first new request. ( #8505 , #8486 , thanks @liugedragon ) 
 Older records with dates saved in seconds show the right day. ( #8531 , #8532 , #8530 , thanks @shuhuNB515 ; #8503 , thanks @WongTsunhei ) 
 
 Other fixes 
 
 Skipped tools can be written as a list in settings. ( #8471 , thanks @rtmalikian ) 
 OpenAI-compatible providers use all three fallback tries. ( #8484 , thanks @Ethan-Wang-dev ) 
 Cloud sync keeps its pause and waiting time after a failed check. ( #8479 , thanks @Ethan-Wang-dev ) 
 Top of mind learns missing how-to steps from live sessions, as intended. The setting is "Learn missing how-to steps". ( #8478 , thanks @Ethan-Wang-dev ) 
 The search index recovers by itself after the database was busy, and helper processes that were stopped are no longer waited on. ( #8533 , #8528 , thanks @Ethan-Wang-dev ) 
 History import skips the copied opening in Codex forks. ( #8476 , thanks @Ethan-Wang-dev ) 
 Recovery: deleting a Codex session no longer blocks recovering a Claude one, and OpenCode 2 tasks replay in order. ( #8481 , #8527 , thanks @JennyMa11 ) 
 Codex gets the full handoff when there is room for it. ( #8506 , thanks @JennyMa11 ) 
 Open tasks that fit in the response are all shown. ( #8485 , thanks @liugedragon ) 
 With title deduplication on, if (loading) and if (!loading) stay two notes. ( #8499 , thanks @liugedragon ) 
 Folder CLAUDE.md files skip folders outside a sparse checkout and keep their days in order. ( #8480 , #8504 , #8513 , thanks @liugedragon ) 
 Importing takes one export file at a time and says so, and Markdown exports keep every --ids group. ( #8488 , #8497 , thanks @liugedragon ) 
 Saved Bash previews show colored warnings. ( #8498 , thanks @liugedragon ) 
 Goose: digests stay within their size limit, and the 2026 recap counts Goose sessions. ( #8526 , thanks @Afloat16 ; #8514 , thanks @liugedragon ) 
 The cost report rounds after adding up. ( #8475 , thanks @liugedragon ) 
 /owner-goals tells agent-written prompts from yours when they hold Windows paths or tabs. ( #8521 , thanks @iskhakovzak )

</details>
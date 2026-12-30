---
id: inbox_a03c37a0
date: 2026-12-29
source_ref: "[[00-inbox/2026-12-29/0341-claude-mem-releases-v18-1-2-7b21]]"
title: "v18.1.2"
url: https://github.com/thedotmack/claude-mem/releases/tag/v18.1.2
source: claude-mem-releases
published_at: 2026-12-29T17:42:51+00:00
fetched_at: 2026-12-30T03:48:42.898131+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "修正 Claude-Mem 在超大歷史下背景計數搶資源、即時擷取漏存的問題。 **Why** 18.1.1 中 worker 在大量歷史下仍持續逐回合計數，原文量測到 2 GB 歷史時，期間多數新活動未被保存。 **How** worker 不再自行計數，改由使用者手動執行 backfill；手動計數或 backfill 會分段休息，讓即時擷取能插入。 **What** 需要看計數時執行 `npx claude-mem observer backfill-titans`；另新增 Mapbox、Mailgun、Gemini、Slack browser session、GitHub App token 的遮蔽規則。"
key_points:
  - "worker 不再自動計數，查看計數需手動執行 `npx claude-mem observer backfill-titans`（原文）"
  - "自行啟動的計數或 backfill 會分段休息，即時擷取可在過程中完成（#8473，針對 #8430）"
  - "新增 Mapbox、Mailgun、Gemini、Slack browser session、GitHub App token 的遮蔽（#8425、#8426、#8435–#8437）"
tags: [claude-mem, background-jobs, backpressure, live-capture, privacy]
topics: [agents.coding_agents, engineering.architecture]
importance: 3
novelty: 2
insight_quality: 3
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## v18.1.2

修正 Claude-Mem 在超大歷史下背景計數搶資源、即時擷取漏存的問題。

**Why** 18.1.1 中 worker 在大量歷史下仍持續逐回合計數，原文量測到 2 GB 歷史時，期間多數新活動未被保存。

**How** worker 不再自行計數，改由使用者手動執行 backfill；手動計數或 backfill 會分段休息，讓即時擷取能插入。

**What** 需要看計數時執行 `npx claude-mem observer backfill-titans`；另新增 Mapbox、Mailgun、Gemini、Slack browser session、GitHub App token 的遮蔽規則。

### 重點
- worker 不再自動計數，查看計數需手動執行 `npx claude-mem observer backfill-titans`（原文）
- 自行啟動的計數或 backfill 會分段休息，即時擷取可在過程中完成（#8473，針對 #8430）
- 新增 Mapbox、Mailgun、Gemini、Slack browser session、GitHub App token 的遮蔽（#8425、#8426、#8435–#8437）

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v18.1.2)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Live capture keeps working with a large history 
 18.1.1 kept the worker answering, but with a very large history it was still busy counting past turns long after your first session ended, and most new activity in that time was not saved. 
 
 The worker no longer counts past turns by itself. To see the count, run npx claude-mem observer backfill-titans . 
 A count or backfill you start yourself now takes breaks , so live capture can get through while it runs. 
 Thanks to @AlexanderKrum666 for testing 18.1.1 on a 2 GB history and measuring what was lost. ( #8473 , for #8430 ) 
 
 If you turned off updates or went back to 18.0.1 because of this, 18.1.2 is the version to try. 
 Privacy 
 
 More keys and tokens are redacted: Mapbox, Mailgun, Gemini, Slack browser sessions and new GitHub App tokens. ( #8425 , #8426 , thanks @sameerkali ; #8435 , #8436 , #8437 , thanks @SakethKarumanchi ) 
 The gateway redacts passwords in URLs that have no username or contain an @ . ( #8429 , thanks @Ethan-Wang-dev ) 
 Cleaned stories leave out phone numbers from any country and passwords written as "is:" or "was:". ( #8438 , thanks @SakethKarumanchi ; #8414 , thanks @Ethan-Wang-dev ) 
 Your public page no longer offers private sections whose heading only contains a matching word, such as "Workouts". ( #8440 , thanks @SakethKarumanchi ) 
 
 Search and code reading 
 
 Folder searches match Windows network shares whatever the case, and paths copied from Windows work on Mac and Linux. ( #8465 , #8443 , thanks @liugedragon ) 
 Smart search keeps symbols in repositories with hundreds of files. ( #8444 , thanks @praffulomg ) 
 .C and .H files are read as C++, and a decorated field no longer sticks to the member below it. ( #8459 , thanks @liugedragon ; #8445 , thanks @praffulomg ) 
 The viewer shows the matching text for searches that mix scripts. ( #8451 , thanks @liugedragon ) 
 The timeline rejects malformed observation IDs instead of reading them as dates. ( #8446 , thanks @liugedragon ) 
 The repo index counts files with special names or merge conflicts correctly, and no longer repeats paths. ( #8454 , #8463 , thanks @liugedragon ; #8457 , thanks @liuyinchu ) 
 
 Codex, OpenClaw, Hermes and Kimi 
 
 Codex: forked conversations are archived whole, and forks, restarts and imports keep the right turn. ( #8464 , thanks @Ethan-Wang-dev ; #8449 , #8450 , thanks @JennyMa11 ; #8422 , thanks @xqnode ) 
 Codex: file context works for routes that start with + . ( #8448 , thanks @liugedragon ) 
 OpenClaw: agents that share a channel keep separate sessions after a restart. ( #8461 , thanks @JennyMa11 ) 
 OpenClaw: install allows conversation hooks and remembers the memory plugin it replaces, and uninstall cleans up its allow entry. ( #8410 , #8411 , #8412 , thanks @GGGODLIN ) 
 OpenClaw: /claude-mem-timeline reads a single depth as the number of entries before. ( #8428 , thanks @Ethan-Wang-dev ) 
 Hermes: a full queue no longer costs extra work, and late turns after a session switch are ignored. ( #8452 , #8453 , thanks @Afloat16 ) 
 Kimi: lookups stay within the current turn. ( #8409 , thanks @GGGODLIN ) 
 
 Other fixes 
 
 Top of mind: a title or a rule's place can be cleared, and importing the same file again writes nothing. ( #8462 , thanks @Ethan-Wang-dev ) 
 Viewer: / no longer takes focus from an open image, session times stay distinct when clocks go back, and nested project paths stay distinct on Windows. ( #8460 , #8424 , #8458 , thanks @liugedragon ) 
 My Work: finished tasks and work-state calls are credited to the right conversation and agent. ( #8413 , thanks @GGGODLIN ; #8441 , thanks @liugedragon ) 
 Work view: a Chinese or Japanese request's title ends at its first sentence. ( #8439 , thanks @SakethKarumanchi ) 
 Cost report: only the time inside the report's window counts, and merges and releases after a heredoc are found. ( #8466 , thanks @liugedragon ; #8433 , thanks @SakethKarumanchi ) 
 Bug reports show session counts and installed versions again. ( #8432 , #8434 , thanks @SakethKarumanchi ) 
 Projects: the project name follows a changed git origin, and Grok Bot agents named in non-Latin scripts get their own projects. ( #8447 , thanks @liugedragon ; #8442 , thanks @amirhsi ) 
 Standup no longer sees agreement that isn't there in files with Windows line endings. ( #8420 , thanks @liugedragon ) 
 Cowork search uses the whole query when --limit is left out. ( #8431 , thanks @SakethKarumanchi ) 
 Telegram messages format project names in backticks correctly, and the gateway accepts more valid YAML. ( #8423 , thanks @xqnode ; #8427 , thanks @Ethan-Wang-dev )

</details>
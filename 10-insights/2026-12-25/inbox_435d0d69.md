---
id: inbox_435d0d69
date: 2026-12-25
source_ref: "[[00-inbox/2026-12-25/1319-claude-mem-releases-v17-20-5-0a42]]"
title: "v17.20.5"
url: https://github.com/thedotmack/claude-mem/releases/tag/v17.20.5
source: claude-mem-releases
published_at: 2026-12-25T01:51:24+00:00
fetched_at: 2026-12-29T13:56:56.278581+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "停止、重啟或更新時不再誤殺與舊 PID 重用的無關程式。 **Why** 重開機或崩潰後，claude-mem 仍保存舊 helper 的 PID，系統可能已把該號碼分給其他程式。 **How** 停止前先檢查程序的啟動時間，晚於 claude-mem 記錄寫入時間的程序一律不動。 **What** claude-mem v17.20.5 發布；同版也讓 OMP 在設定 HTTP proxy 時直接連本機 worker，Codex 等 host 啟動 session 時會換掉過期的 hook launcher，My Work 可選用已登入的 Claude Code 帳號產生摘要（預設關閉）。"
key_points:
  - "重開機或崩潰後，舊 PID 可能已被其他程式重用；現在會比對程序啟動時間，較晚啟動的程序不會被停止（#8077，由 @doosexpressy-dev 在 #8075 回報）"
  - "OMP 設定 proxy 時改為直接連本機 worker，修正 prompt、tool call 與 summary 因 proxy 無法連到而未被儲存的問題（#8076）"
  - "My Work 的 summary provider 可選 Claude Code，預設關閉；新增 CLAUDE_MEM_OBSERVER_EFFORT 與 CLAUDE_MEM_WORK_VIEW_CLAUDE_EFFORT 設定，預設為空、不改變行為（#8042、#8052、#8053）"
tags: [process-management, pid-reuse, proxy, release-notes]
topics: [engineering.architecture, agents.coding_agents]
importance: 2
novelty: 2
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## v17.20.5

停止、重啟或更新時不再誤殺與舊 PID 重用的無關程式。

**Why** 重開機或崩潰後，claude-mem 仍保存舊 helper 的 PID，系統可能已把該號碼分給其他程式。

**How** 停止前先檢查程序的啟動時間，晚於 claude-mem 記錄寫入時間的程序一律不動。

**What** claude-mem v17.20.5 發布；同版也讓 OMP 在設定 HTTP proxy 時直接連本機 worker，Codex 等 host 啟動 session 時會換掉過期的 hook launcher，My Work 可選用已登入的 Claude Code 帳號產生摘要（預設關閉）。

### 重點
- 重開機或崩潰後，舊 PID 可能已被其他程式重用；現在會比對程序啟動時間，較晚啟動的程序不會被停止（#8077，由 @doosexpressy-dev 在 #8075 回報）
- OMP 設定 proxy 時改為直接連本機 worker，修正 prompt、tool call 與 summary 因 proxy 無法連到而未被儲存的問題（#8076）
- My Work 的 summary provider 可選 Claude Code，預設關閉；新增 CLAUDE_MEM_OBSERVER_EFFORT 與 CLAUDE_MEM_WORK_VIEW_CLAUDE_EFFORT 設定，預設為空、不改變行為（#8042、#8052、#8053）

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.5)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

claude-mem no longer stops other programs 
 
 Stopping, restarting or updating claude-mem could close an unrelated program. After a reboot or a crash, claude-mem still had the process numbers of its old helpers on file. If your system had since given one of those numbers to another program, claude-mem stopped that program, on Windows together with everything it had started. It now checks when a process started, and leaves alone any that started after its own record was written. ( #8077 , reported by @doosexpressy-dev in #8075 ) 
 
 OMP saves your work again behind an HTTP proxy 
 
 The OMP hook reaches the worker on your own machine directly when a proxy is set. If the proxy could not reach your machine, no prompt, tool call or summary was saved and no memory was added. ( #8076 by @socaseinpoint ) 
 
 Hooks stay current on every host 
 
 Codex, T3 Code and the other hosts now replace an outdated hook launcher when a session starts, as Claude Code already did. doctor compares against the installed plugin, and teambrain status shows your local versions. ( #8064 by @Screddyice ) 
 doctor warns when a Codex or Antigravity plugin copy is older than your install, and names the command that refreshes it. ( #8044 by @nanami7777777 ) 
 
 My Work, TeamBrain and the observer 
 
 My Work can write its card summaries with your signed-in Claude Code account. Choose Claude Code under My Work summary provider ; it is off until you do. ( #8042 , #8052 by @mehmetcelik7 ) 
 New settings CLAUDE_MEM_OBSERVER_EFFORT and CLAUDE_MEM_WORK_VIEW_CLAUDE_EFFORT choose the effort Claude uses. Both are empty by default, which changes nothing. ( #8053 by @mehmetcelik7 ) 
 TeamBrain sorts shared folders by recent use and shows how many notes each one has. ( #7776 by @ajsai47 ) 
 Rules tied to files also match when text follows the path without a space, as in Japanese, Korean, Thai and Chinese. ( #8049 by @LeviReisJs ) 
 
 Code outlines and symbol search 
 All by @LeviReisJs : 
 
 Descriptions: comments above multi-line decorators, Rust attributes and C++ template lines are found, and so are block comments in Lua, Haskell, Ruby and Pascal, -- comments and one-line blocks. A CSS * rule is no longer read as a comment. ( #8058 , #8065 , #8066 ) 
 Opening a symbol by name: Owner.method works when the owner sits inside a namespace or module, and Store::reset style names work in more languages. A Python function with @overload signatures opens its implementation. Haskell operators are found with or without parentheses. ( #8048 , #8050 , #8068 , #8069 ) 
 JavaScript and TypeScript: functions in an object, functions without a body in .d.ts files, interface methods and re-exports are listed. Class headers keep the braces inside them. ( #8054 , #8061 , #8067 , #8070 , #8073 ) 
 C and C++: template specializations, pointer and array typedefs, function-like macros and names in parentheses are listed. ( #8047 , #8051 , #8055 , #8060 ) 
 Functions held in a variable or constant are listed in Go, PHP, C++, Python, Kotlin, Scala, Ruby, Swift and Lua tables. ( #8046 , #8056 , #8062 ) 
 More languages: Go interface methods, SQL materialized views, types and triggers, CSS media queries, Zig error sets, and Haskell type families and foreign imports. ( #8045 , #8057 , #8059 , #8073 , #8074 ) 
 
 Skills 
 
 The memory scripts send the local API token, so they no longer get a 401. ( #8005 by @KhadeerBasha1232 ) 
 owner-goals reads Codex sessions from CODEX_HOME . ( #7999 by @KhadeerBasha1232 ) 
 The agent cost report takes the PR number and tag from the command, counts merges and publishes that start with a variable, and no longer flags addresses that only end in a denied name. ( #8011 , #8013 , #8017 by @KhadeerBasha1232 )

</details>
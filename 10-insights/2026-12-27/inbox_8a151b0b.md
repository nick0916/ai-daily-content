---
id: inbox_8a151b0b
date: 2026-12-27
source_ref: "[[00-inbox/2026-12-27/1319-claude-mem-releases-v17-21-0-d4fd]]"
title: "v17.21.0"
url: https://github.com/thedotmack/claude-mem/releases/tag/v17.21.0
source: claude-mem-releases
published_at: 2026-12-27T05:07:56+00:00
fetched_at: 2026-12-29T13:56:21.259434+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "claude-mem 的 Endless Mode 把已寫入 observation 的工具呼叫移出對話，讓長 session 的 token 成本下降。 **Why** 編碼 agent 每次請求都會重送所有工具呼叫與結果，session 越長成本越高。 **How** 工具工作一旦有對應 observation，就移出對話，只保留一行時間軸摘要；使用者與模型的文字保留，預設關閉，需設定 `CLAUDE_MEM_ENDLESS_MODE_ENABLED` 為 true，且需 Claude Code 2.1.347 以上的互動式 session。 **What** 新增 Wire Gateway（`claude-mem wire connect codex`），讓無 hook 的 agent 也能共用記憶；某份已存的 benchmark 中，同一批練習每 session 從 $1.28 降到 $0.42，但原文提醒部分短 Codex 執行反而更貴。"
key_points:
  - "只移除工具呼叫與結果，使用者與模型的文字保留；需先有 observation 才會折疊"
  - "已存 benchmark：同批練習每 session $0.42 對比 $1.28，但部分短 Codex 執行成本更高"
  - "Wire Gateway：`claude-mem wire connect codex` 接上本機 relay，`wire routes endless on` 啟用 Endless Mode"
tags: [endless-mode, context-management, token-cost, wire-gateway, claude-mem]
topics: [agents.coding_agents, engineering.inference]
importance: 3
novelty: 4
insight_quality: 3
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## v17.21.0

claude-mem 的 Endless Mode 把已寫入 observation 的工具呼叫移出對話，讓長 session 的 token 成本下降。

**Why** 編碼 agent 每次請求都會重送所有工具呼叫與結果，session 越長成本越高。

**How** 工具工作一旦有對應 observation，就移出對話，只保留一行時間軸摘要；使用者與模型的文字保留，預設關閉，需設定 `CLAUDE_MEM_ENDLESS_MODE_ENABLED` 為 true，且需 Claude Code 2.1.347 以上的互動式 session。

**What** 新增 Wire Gateway（`claude-mem wire connect codex`），讓無 hook 的 agent 也能共用記憶；某份已存的 benchmark 中，同一批練習每 session 從 $1.28 降到 $0.42，但原文提醒部分短 Codex 執行反而更貴。

### 重點
- 只移除工具呼叫與結果，使用者與模型的文字保留；需先有 observation 才會折疊
- 已存 benchmark：同批練習每 session $0.42 對比 $1.28，但部分短 Codex 執行成本更高
- Wire Gateway：`claude-mem wire connect codex` 接上本機 relay，`wire routes endless on` 啟用 Endless Mode

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v17.21.0)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Endless Mode: long sessions stay small 
 A coding agent sends every tool call and result again on every request. Endless Mode takes finished tool work out of the conversation once claude-mem has written an observation for it, and leaves that observation's one-line timeline entry in its place. It is off until you turn it on. ( #8222 ) 
 
 In Claude Code it runs inside the plugin, with nothing between Claude Code and its provider. Set CLAUDE_MEM_ENDLESS_MODE_ENABLED to true in ~/.claude-mem/settings.json . It needs an interactive session on Claude Code 2.1.347 or later. How it works 
 In Codex and other agents it runs in the new Wire Gateway: claude-mem wire connect codex , then claude-mem wire routes endless on . It understands Codex's code mode, where one script makes many tool calls. 
 Your words and the model's words stay. Only tool calls and their results fold, and only once an observation exists. 
 Savings depend on the session. In a saved benchmark the same exercises were solved at $0.42 a session against $1.28, and some short Codex runs cost more. Compare a few of your own sessions. 
 
 Wire Gateway: one memory for agents without hooks 
 
 claude-mem wire connect points an agent at a small relay on your computer. The relay passes each request on with the agent's own key, and can turn the traffic into memories. ( #8222 ) 
 claude-mem wire preview shows the change first, claude-mem wire disconnect puts everything back, and claude-mem uninstall disconnects every agent before it removes anything. 
 Nothing is connected by an install or an update. An agent signed in with a subscription is refused unless you allow it. Guide 
 
 Codex capture and recovery 
 
 Two quick turns with the same words, such as continue , are kept as two prompts. ( #8212 by @Puipipi ) 
 An observation is saved under the project its work was captured in, even when the checkout changes before the answer arrives, and recovery does the same. ( #8213 by @Puipipi , #8219 by @JennyMa11 ) 
 Recovery keeps the original folder and agent, stays within its budget when its context fills, shows what was sent while it runs, and counts gaps per app. ( #8201 , #8202 , #8200 by @Puipipi , #8216 by @JennyMa11 ) 
 Recovery refuses to start when the text it would send changed after you previewed it, for example through a sync. ( #8227 by @JennyMa11 ) 
 A timed-out observer client is replaced before its slot is used again, and hooks that fire inside the observer's own session are refused. ( #8199 , #8197 by @Puipipi ) 
 The Codex CLI from the Windows Store is found again after a Store update. ( #8196 by @Puipipi ) 
 CLAUDE_MEM_CODEX_FIELD_CONDENSE_BACKLOG lets a busy session skip shortening long fields. Off by default. ( #8214 by @Puipipi ) 
 A script compares one Codex session file with what claude-mem captured, without sending anything. ( #8215 by @Puipipi ) 
 When a live event is skipped, the log says why without showing its contents. ( #8203 by @Puipipi ) 
 
 Privacy 
 
 Keys from 23 more services are redacted before anything is saved: 1Password, age, Apify, Duffel, Neon, ReadMe and Shippo, and 16 more in one change. ( #8193 , #8195 , #8205 , #8206 , #8207 , #8208 , #8209 , #8210 by @sambam0 ) 
 
 Search and memory 
 
 Opening an observation names the tool calls behind it. ( #8185 by @junnhwan , who also reported it in #8182 ) 
 A session summary keeps the files its turn saved, so searching for a file finds it. ( #8186 by @junnhwan , who also reported it in #8184 ) 
 When only some memories were merged into another project, search shows those and no others. Searching a project covers every project merged into it. ( #8181 by @dark13b , #8218 by @JennyMa11 ) 
 A relative folder matches only itself. ( #8221 by @rtmalikian , who also reported it in #8220 ) 
 Opening a file no longer brings up history from another, unmerged branch, and neither does the memory search beside it. ( #8230 by @junnhwan , who also reported it in #8228 ) 
 In Claude Code and Cursor, a turn that ends without a written reply is no longer summarized with the previous turn's answer. ( #8231 by @junnhwan , who also reported it in #8229 ) 
 With many worktrees of one repository, a save refreshes at most four of them, and a refresh no longer misses a write to a newly added project. This is the part of #8154 that was still open. ( #8211 , #8194 by @JennyMa11 ) 
 
 Everything else 
 
 TeamBrain finds your team again when the saved one is a team you left and you are in only one other. ( #8224 by @Screddyice ) 
 For people working on claude-mem: npm run eval:retrieval scores search, the timeline and top of mind for free, and npm run eval:harness compares Claude Code and Codex with and without claude-mem on six two-session coding tasks. ( #8223 ) 
 A voight preset for the OpenAI-compatible provider. ( #8192 by @Seenfinity ) 
 An app that blocks outgoing connections can no longer start or replace the worker everyone else shares. ( #8198 by @Puipipi ) 
 My Work shows a repeated quote once, keeps Chinese and Japanese sentences whole, and never cuts a character in half. ( #8189 , #8190 , #8191 by @liugedragon ) 
 The viewer shows long file paths in full in search excerpts, and lists long runs of repeated prompts faster. ( #8187 , #8188 by @liugedragon )

</details>
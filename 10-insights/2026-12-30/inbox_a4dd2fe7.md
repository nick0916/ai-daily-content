---
id: inbox_a4dd2fe7
date: 2026-12-30
source_ref: "[[00-inbox/.../inbox_a4dd2fe7]]"
title: "v18.3.0"
url: https://github.com/thedotmack/claude-mem/releases/tag/v18.3.0
source: claude-mem-releases
published_at: 2026-12-30T22:14:07+00:00
fetched_at: 2026-12-31T00:35:24.099049+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓 Claude-Mem 能直接從聊天連到其他 AI 應用，並加強隱私遮蔽與團隊共享。 **What** v18.3.0 新增聊天中的連接卡片，Claude、Cursor、VS Code 可一鍵帶入設定，ChatGPT、Gemini、Grok、Perplexity 則複製網址並開啟對應頁面；金鑰在儲存前會被遮蔽，加入 TeamBrain 團隊時可自動建立共享資料夾，--no-share 可略過。"
key_points:
  - "聊天中的連接卡片：Claude、Cursor、VS Code 自動帶入設定；ChatGPT、Gemini、Grok、Perplexity 複製網址後開啟（#8540）"
  - "隱私：終端機輸出與待辦清單中的金鑰在儲存前遮蔽（#8557、#8563）；其他網頁無法重啟 worker 或讀取診斷資料（#8574、#8579）"
  - "TeamBrain：以邀請加入團隊時自動建立一組共享資料夾，既有分享設定不變，--no-share 可跳過（#8545）"
tags: [claude-mem, privacy, redaction, team-sharing, memory]
topics: [product_and_org.product, security]
importance: 3
novelty: 2
insight_quality: 3
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## v18.3.0

讓 Claude-Mem 能直接從聊天連到其他 AI 應用，並加強隱私遮蔽與團隊共享。

**What** v18.3.0 新增聊天中的連接卡片，Claude、Cursor、VS Code 可一鍵帶入設定，ChatGPT、Gemini、Grok、Perplexity 則複製網址並開啟對應頁面；金鑰在儲存前會被遮蔽，加入 TeamBrain 團隊時可自動建立共享資料夾，--no-share 可略過。

### 重點
- 聊天中的連接卡片：Claude、Cursor、VS Code 自動帶入設定；ChatGPT、Gemini、Grok、Perplexity 複製網址後開啟（#8540）
- 隱私：終端機輸出與待辦清單中的金鑰在儲存前遮蔽（#8557、#8563）；其他網頁無法重啟 worker 或讀取診斷資料（#8574、#8579）
- TeamBrain：以邀請加入團隊時自動建立一組共享資料夾，既有分享設定不變，--no-share 可跳過（#8545）

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v18.3.0)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

# v18.3.0

Connect Claude-Mem to another app without leaving the chat 
 
 One line draws the connect card inside a chat. Paste it into any chat that can draw a widget: . Pick your app and press one button. 
 Claude, Cursor and VS Code open with everything filled in. ChatGPT, Gemini, Grok and Perplexity get the address copied and open at the right page. Apps on your computer get one command to copy. 
 The card follows the chat's light or dark colors. It sends nothing anywhere and holds no codes or keys. How to use it ( #8540 ) 
 
 Recent facts stay in new sessions 
 
 When the startup context runs over its limit, the newest facts now stay in. Going over by one character used to drop them all. ( #8541 , thanks @Screddyice ) 
 
 Notes land where the work happened 
 
 Resume a Claude Code conversation from a worktree, and its notes go to that worktree's project. ( #8537 , thanks @GGGODLIN ) 
 A timeline with a date range now starts from a note inside that range. ( #8535 , thanks @fireheartjerry ) 
 Queue a message in Pi while it is still answering, and the first turn gets its summary too. ( #8580 , thanks @socaseinpoint ) 
 smart_outline , smart_search and smart_unfold list React components made with forwardRef or memo . ( #8567 , thanks @EZA2405 ) 
 Rules written in Russian apply when the prompt uses the same words in another case. ( #8555 , thanks @SaneSanders ) 
 Looking up earlier work no longer misses an older finding when the newest two are about the missed turn. ( #8552 , thanks @jaymedcx ) 
 Searching the viewer for a word with a Turkish dotted İ highlights the right text. Repeated log lines expand separately. ( #8546 , #8566 , thanks @tanecoli and @amShivRai ) 
 
 Privacy 
 
 Folders in CLAUDE_MEM_EXCLUDED_PROJECTS are left out when the setting is written as a list, not only as comma-separated text. ( #8536 , thanks @Aman4563 ) 
 claude-mem memory ingest skips excluded projects as well. ( #8562 , thanks @Umais-Adeed ) 
 Keys in colored terminal output are redacted before they are saved. ( #8557 , thanks @Mort1d ) 
 Keys in work-state to-do lists are redacted before they are saved. ( #8563 , thanks @Umais-Adeed ) 
 works in any letter case, like . ( #8573 , thanks @DeryFerd ) 
 Other pages open in a browser on your computer can no longer restart the worker, or read its diagnostics, saved advice or sync status. ( #8574 , #8579 , thanks @DeryFerd ) 
 Wire Gateway keeps a masked key masked in the fields it never fills back in. ( #8575 , thanks @DeryFerd ) 
 
 Faster file history 
 
 Looking up what happened to a file reads far less from the database when it has a long history. ( #8542 , thanks @ramizwebti ) 
 Refreshing a folder's CLAUDE.md reads only the notes it shows. ( #8554 , thanks @ramizwebti ) 
 
 TeamBrain sharing 
 
 Joining with an invite sets up a starting set of shared folders for that team. Sharing choices you already made stay as they are, connected apps and older work stay out, and --no-share skips it. ( #8545 , thanks @Screddyice ) 
 Ask your agent to file new outcomes automatically from one project, one repository or one owner's repositories. It shows you the rule before saving it. ( #8547 , thanks @Screddyice ) 
 On hosts that support it, owners and admins can manage shared folders and matching phrases, and see who is syncing and what arrived. ( #8548 , #8551 , thanks @Screddyice ) 
 Sharing opens the team you picked, and slow or failed reads are tried once more. ( #8544 , #8560 , thanks @Screddyice ) 
 My Work recognizes ChatGPT, Grok Bot and Cursor, and lists your personal agent access separately from your team's. ( #8549 , thanks @Screddyice ) 
 
 Settings, sync and Windows 
 
 Comma-separated settings also work when they are written as a list. ( #8565 , thanks @Umais-Adeed ) 
 One synced record with an impossible date no longer stops everything after it. ( #8576 , thanks @DeryFerd ) 
 The sync service stops reading an upload once it passes the size limit. ( #8578 , thanks @DeryFerd ) 
 2026 , me hide and me film run on Windows when Bun was installed with npm. ( #8561 , thanks @Lupin133 ) 
 Deleting a key from a settings file with comments keeps the other keys on that line. ( #8553 , thanks @Kelpy2004 ) 
 
 Integrations 
 
 The eve template can search and read an Atomic Mail inbox. It is off until you set it up. ( #8564 , thanks @7supersayin ) 
 claude-mem imessage reads settings and contacts saved with a byte order mark, which some Windows tools add. ( #8559 , thanks @z1-0 ) 
 Hindsight exports give projects with non-Latin names their own tag. ( #8558 , thanks @Floopi10 ) 
 Goose no longer keeps the previous project's digest. ( #8568 , thanks @Afloat16 ) 
 
 Flatkey 
 
 The setup page and the key hint now show the right key prefix. ( #8538 , #8539 , thanks @AM-young-fun )

</details>
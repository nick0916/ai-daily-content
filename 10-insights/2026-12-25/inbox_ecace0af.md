---
id: inbox_ecace0af
date: 2026-12-25
source_ref: "[[00-inbox/2026-12-25/1319-claude-mem-releases-v17-20-6-00bc]]"
title: "v17.20.6"
url: https://github.com/thedotmack/claude-mem/releases/tag/v17.20.6
source: claude-mem-releases
published_at: 2026-12-25T17:58:17+00:00
fetched_at: 2026-12-29T13:56:56.276711+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "忙碌的 Windows 上事件存檔不再每筆都啟動 git，避免事件因等待而遺失。 **Why** worker 為每個事件啟動 git 並等待結果，等待堆積後 hooks 會放棄，事件因此沒有被存下。 **How** 改為每個資料夾只向 git 查詢一次，只有該資料夾的 repo 變更時才重新查詢。 **What** claude-mem v17.20.6 發布；同版也讓瀏覽器 setup 的最近對話與工具上傳預設不勾選、Cloud Sync 試用的面板可用 CLAUDE_MEM_CLOUD_SYNC_PANEL=off 關閉，並擴充遮蔽 Vercel、Square token 與 Azure 連線字串中的金鑰。"
key_points:
  - "每個資料夾只向 git 查詢一次，repo 變更時才重查，My Work 的 git 啟動次數也大幅減少（#8122，由 @LuckVd 修正，@Gekkeloetje 與 @Lamona1226 回報）"
  - "瀏覽器 setup 中最近對話與偵測到的工具預設不勾選，產品改善選項預設關閉，完成設定時不上傳任何內容（#8120）"
  - "新增遮蔽 Vercel、Square token、應用程式密鑰與 Azure 連線字串中的金鑰，以及 sops -d、az storage account keys list 等指令的輸出（#8109 等）"
tags: [git-caching, windows, privacy-default, secret-redaction]
topics: [engineering.architecture, security]
importance: 2
novelty: 2
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## v17.20.6

忙碌的 Windows 上事件存檔不再每筆都啟動 git，避免事件因等待而遺失。

**Why** worker 為每個事件啟動 git 並等待結果，等待堆積後 hooks 會放棄，事件因此沒有被存下。

**How** 改為每個資料夾只向 git 查詢一次，只有該資料夾的 repo 變更時才重新查詢。

**What** claude-mem v17.20.6 發布；同版也讓瀏覽器 setup 的最近對話與工具上傳預設不勾選、Cloud Sync 試用的面板可用 CLAUDE_MEM_CLOUD_SYNC_PANEL=off 關閉，並擴充遮蔽 Vercel、Square token 與 Azure 連線字串中的金鑰。

### 重點
- 每個資料夾只向 git 查詢一次，repo 變更時才重查，My Work 的 git 啟動次數也大幅減少（#8122，由 @LuckVd 修正，@Gekkeloetje 與 @Lamona1226 回報）
- 瀏覽器 setup 中最近對話與偵測到的工具預設不勾選，產品改善選項預設關閉，完成設定時不上傳任何內容（#8120）
- 新增遮蔽 Vercel、Square token、應用程式密鑰與 Azure 連線字串中的金鑰，以及 sops -d、az storage account keys list 等指令的輸出（#8109 等）

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.6)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Saving keeps up on a busy Windows PC 
 
 claude-mem no longer starts git for every event. The worker looked up the project of each event by starting git and waiting for it. On a busy Windows PC those waits piled up, hooks gave up and events were not saved. It now asks git once per folder and asks again when the folder's repository changes. My Work also opens with far fewer git starts. ( #8122 by @LuckVd , reported by @Gekkeloetje in #8121 and @Lamona1226 in #8119 ) 
 
 Setup uploads nothing unless you choose it 
 
 In browser setup, recent conversations and every detected tool now start unticked. The page shows in full what an upload would send and who receives it, and the product-improvement choice starts off. Setup finishes without uploading anything. ( #8120 ) 
 
 Cloud Sync 
 
 On a Mac, Claude Desktop and Codex Desktop can show a small panel after a compaction during a Cloud Sync trial with no card saved. Not now hides it, it shows at most three times per trial, and CLAUDE_MEM_CLOUD_SYNC_PANEL=off turns it off. On Windows it is off unless you turn it on. ( #7747 , #7748 by @ajsai47 ) 
 claude-mem telemetry enable can link this install's usage data to your Cloud Sync account. It asks first, and the default is no. ( #8078 by @ajsai47 ) 
 
 Secrets stay out of memory 
 
 Redaction now covers Vercel tokens, Square tokens and application secrets, and the key in Azure connection strings, along with the output of more commands that print secrets, such as sops -d and az storage account keys list . ( #8109 , #8111 , #8113 , #8115 , #8117 by @KhadeerBasha1232 ) 
 Code and ordinary sentences after cookie: are no longer redacted. ( #8082 by @tanmaythanvi ) 
 
 Search, Pi and skills 
 
 A search limited to files no longer returns every prompt in the project. ( #8086 by @mmoore950 ) 
 Repo index traces find files without an extension by name. ( #8118 by @liuyinchu ) 
 In Pi, a turn's summary waits for a retried reply, so it includes the answer you got. ( #8079 by @socaseinpoint ) 
 The agent cost report counts prompts typed in the Claude desktop app, and merges, publishes and reverts run in PowerShell. ( #8084 , #8085 by @mmoore950 ) 
 owner-goals leaves out prompts that a Codex fork copied from its parent. ( #8087 by @mmoore950 ) 
 
 Code outlines 
 All by @KhadeerBasha1232 : 
 
 .pyi stubs are read as Python and .hxx headers as C++. ( #8105 ) 
 Files loaded by Shell, Lua, Zig and PHP scripts are listed as imports. ( #8107 ) 
 Outlines also list SQL procedures, Swift macros and associated types, Haskell pattern synonyms and instances, Scala package objects, Delphi helpers and CSS @scope blocks. ( #8089 , #8091 , #8093 , #8095 , #8097 , #8099 , #8101 , #8103 )

</details>
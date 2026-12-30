---
id: inbox_8f9c5ec8
date: 2026-12-28
source_ref: "[[00-inbox/2026-12-28/1319-claude-mem-releases-v18-0-1-014a]]"
title: "v18.0.1"
url: https://github.com/thedotmack/claude-mem/releases/tag/v18.0.1
source: claude-mem-releases
published_at: 2026-12-28T05:51:40+00:00
fetched_at: 2026-12-29T13:56:21.257920+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "claude-mem 的 worker 在 macOS 斷開鑰匙圈後，下一個 prompt 會自動替換它，恢復儲存。 **Why** 長時間運行的 worker 失去鑰匙圈連線後無法讀取 Claude 登入，記憶會在使用者仍已登入的情況下停止儲存。 **How** 只有在 macOS 確認連線已斷時才觸發替換，每次中斷最多一次；中斷期間的工作不會被重新送出。 **What** Codex 改為在讀取檔案時替換 worker；提示訊息改為建議執行 `npx claude-mem stop` 再 `start`（`restart` 無效）；設定 `CLAUDE_MEM_WORKER_AUTOSTART=false` 則不自動處理。"
key_points:
  - "鑰匙圈連線斷開後，記憶會靜默停止儲存，但使用者仍顯示已登入"
  - "替換每次中斷最多觸發一次，且只在 macOS 確認連線已斷時觸發"
  - "`npx claude-mem restart` 無效，因為舊 worker 會啟動新的，應改用 stop 再 start"
tags: [macos, keychain, claude-mem, worker-lifecycle, bugfix]
topics: [agents.coding_agents]
importance: 2
novelty: 2
insight_quality: 1
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## v18.0.1

claude-mem 的 worker 在 macOS 斷開鑰匙圈後，下一個 prompt 會自動替換它，恢復儲存。

**Why** 長時間運行的 worker 失去鑰匙圈連線後無法讀取 Claude 登入，記憶會在使用者仍已登入的情況下停止儲存。

**How** 只有在 macOS 確認連線已斷時才觸發替換，每次中斷最多一次；中斷期間的工作不會被重新送出。

**What** Codex 改為在讀取檔案時替換 worker；提示訊息改為建議執行 `npx claude-mem stop` 再 `start`（`restart` 無效）；設定 `CLAUDE_MEM_WORKER_AUTOSTART=false` 則不自動處理。

### 重點
- 鑰匙圈連線斷開後，記憶會靜默停止儲存，但使用者仍顯示已登入
- 替換每次中斷最多觸發一次，且只在 macOS 確認連線已斷時觸發
- `npx claude-mem restart` 無效，因為舊 worker 會啟動新的，應改用 stop 再 start

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v18.0.1)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Memory comes back by itself on macOS 
 A worker that has been running for a long time on a Mac can lose its connection to the keychain. From then on it can't read your Claude login, and nothing is saved, even though you are still signed in. 
 
 The next prompt in Claude Code now replaces that worker , and saving resumes. This happens at most once per outage, and only when macOS confirms the connection is gone. Work from the outage is not sent again. 
 The notice gives the right steps. In this case npx claude-mem restart doesn't help, because the old worker starts the new one. The notice now says to run npx claude-mem stop , then npx claude-mem start . 
 In Codex, the worker is replaced when a file is read, not on the prompt. 
 If you set CLAUDE_MEM_WORKER_AUTOSTART=false , your worker is left alone and the notice tells you what to do. 
 
 Thanks to @TheGuyDangerous for finding the cause and fixing it, and to @kibumpark300-hue and @balaliss for the reports. ( #8325 , for #5250 )

</details>
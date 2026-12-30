---
id: inbox_74d363d3
date: 2026-12-27
source_ref: "[[00-inbox/2026-12-27/1319-infoq-main-do-you-know-what-claude-installs-on-your-2cb4]]"
title: "Do You Know What Claude Installs on Your Local Machine While You’re Not Looking?"
url: https://www.infoq.com/news/2026/12/claude-local-machine/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: infoq-main
published_at: 2026-12-27T06:06:00+00:00
fetched_at: 2026-12-29T13:45:26.560935+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "有人檢查 Claude Desktop 在 Mac 上到底存了什麼，發現絕大部分是 AI 自己的虛擬機，而非使用者的檔案。 **What** Giorgio Natili 稽核 macOS 上的 Claude Desktop，發現共 23.6 GB 本機資料，其中包含 Cowork 模式使用的 19 GB Ubuntu 虛擬機，使用者實際工作內容僅約 318 MB。刪除該 VM 的 root image 只會觸發重建；他建議先匯出 session 輸出與設定，再移除 session disk。"
key_points:
  - "Claude Desktop 在 macOS 上佔用 23.6 GB 本機資料，使用者工作內容僅約 318 MB"
  - "Cowork 模式使用 19 GB 的 Ubuntu 虛擬機"
  - "只刪 VM root image 會觸發重建；建議先匯出 session 輸出與設定再移除 session disk"
tags: [claude-desktop, cowork, local-storage, audit, macos]
topics: [foundation_models.claude, security]
importance: 3
novelty: 3
insight_quality: 3
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## Do You Know What Claude Installs on Your Local Machine While You’re Not Looking?

有人檢查 Claude Desktop 在 Mac 上到底存了什麼，發現絕大部分是 AI 自己的虛擬機，而非使用者的檔案。

**What** Giorgio Natili 稽核 macOS 上的 Claude Desktop，發現共 23.6 GB 本機資料，其中包含 Cowork 模式使用的 19 GB Ubuntu 虛擬機，使用者實際工作內容僅約 318 MB。刪除該 VM 的 root image 只會觸發重建；他建議先匯出 session 輸出與設定，再移除 session disk。

### 重點
- Claude Desktop 在 macOS 上佔用 23.6 GB 本機資料，使用者工作內容僅約 318 MB
- Cowork 模式使用 19 GB 的 Ubuntu 虛擬機
- 只刪 VM root image 會觸發重建；建議先匯出 session 輸出與設定再移除 session disk

**原文：** [infoq-main](https://www.infoq.com/news/2026/12/claude-local-machine/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Giorgio Natili's audit of Claude Desktop on macOS found 23.6 GB of local data, including a 19 GB Ubuntu virtual machine used by Cowork mode. Only about 318 MB was user work. Deleting the VM's root image only triggers a rebuild. Natili recommends extracting session outputs and configurations before removing the session disk. By Olimpiu Pop

</details>
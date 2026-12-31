---
id: inbox_09a0528f
date: 2026-12-28
source_ref: "[[00-inbox/.../inbox_09a0528f]]"
title: "Ask HN: Is requiring Full Disk Access for a coding test normal now?"
url: https://news.ycombinator.com/item?id=51090202
source: hackernews
published_at: 2026-12-28T16:44:20+00:00
fetched_at: 2026-12-31T00:32:48.309895+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "求職者質疑：做一份程式測驗，為什麼要給測驗 App 整台電腦的存取權。 **Why** HackerRank 官方說明文件只列出網路攝影機、螢幕檢查與螢幕分享，卻沒提到 Full Disk Access 與 Accessibility，發文者認為對沒有議價空間的求職者不公平。 **How** 發文者指出 macOS 的 Full Disk Access 是範圍很廣的 TCC 授權，會繞過沙盒，而且對象是閉源程式；他選擇直接退出流程，並詢問其他人是用獨立使用者帳號、備用機還是拒絕。 **What** 這是 Hacker News 的 Ask HN 討論：一份 90 分鐘的 HackerRank 測驗要求在 macOS 安裝 Desktop App，並授予螢幕錄製、Accessibility、Full Disk Access 三項權限才能看到題目。原文沒有提供討論串的回覆內容。"
key_points:
  - "HackerRank Desktop App 要求螢幕錄製、Accessibility、Full Disk Access 三項 macOS 權限才能開始 90 分鐘測驗"
  - "官方 Desktop App Mode 文章（2026/12/22 更新）只列出網路攝影機、顯示器檢查與螢幕分享，未提及 Full Disk Access 與 Accessibility"
  - "發文者提出的因應選項：獨立 macOS 使用者帳號、備用機器，或直接拒絕"
tags: [macos-permissions, hackerrank, proctoring, privacy, hiring]
topics: [security]
importance: 2
novelty: 2
insight_quality: 2
insight_type: none
deep_dive_candidate: false
deep_dive_approved: false
---

## Ask HN: Is requiring Full Disk Access for a coding test normal now?

求職者質疑：做一份程式測驗，為什麼要給測驗 App 整台電腦的存取權。

**Why** HackerRank 官方說明文件只列出網路攝影機、螢幕檢查與螢幕分享，卻沒提到 Full Disk Access 與 Accessibility，發文者認為對沒有議價空間的求職者不公平。

**How** 發文者指出 macOS 的 Full Disk Access 是範圍很廣的 TCC 授權，會繞過沙盒，而且對象是閉源程式；他選擇直接退出流程，並詢問其他人是用獨立使用者帳號、備用機還是拒絕。

**What** 這是 Hacker News 的 Ask HN 討論：一份 90 分鐘的 HackerRank 測驗要求在 macOS 安裝 Desktop App，並授予螢幕錄製、Accessibility、Full Disk Access 三項權限才能看到題目。原文沒有提供討論串的回覆內容。

### 重點
- HackerRank Desktop App 要求螢幕錄製、Accessibility、Full Disk Access 三項 macOS 權限才能開始 90 分鐘測驗
- 官方 Desktop App Mode 文章（2026/12/22 更新）只列出網路攝影機、顯示器檢查與螢幕分享，未提及 Full Disk Access 與 Accessibility
- 發文者提出的因應選項：獨立 macOS 使用者帳號、備用機器，或直接拒絕

**原文：** [hackernews](https://news.ycombinator.com/item?id=51090202)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

# Ask HN: Is requiring Full Disk Access for a coding test normal now?

I applied for an engineering role and was sent a 90-minute HackerRank assessment that requires their Desktop App on macOS. Before you can even see a question, the app blocks you from continuing unless you grant: - Screen Recording
- Accessibility
- Full Disk Access On macOS, Full Disk Access isn't a narrow "check system security settings" toggle it's a broad TCC grant that bypasses sandboxing for a closed-source binary. Meanwhile, HackerRank's own "Desktop App Mode" knowledge base article (updated Dec 22, 2026) lists webcam, display checks, and screen sharing, without mentioning Full Disk Access or Accessibility at all. I'm in a position where I can walk away from the process, so I did. My bigger concern is candidates who actually need the job and don't have much leverage to say no. Link to their doc: https://support.hackerrank.com/articles/5973590014-hackerrank-desktop-app-mode How are people handling this? Separate macOS user account, burner machine, or just declining?

</details>
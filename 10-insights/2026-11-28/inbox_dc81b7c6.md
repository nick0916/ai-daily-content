---
id: inbox_dc81b7c6
date: 2026-11-28
source_ref: "[[00-inbox/2026-11-28/0258-hermes-agent-releases-hermes-agent-v0-23-5-5430]]"
title: "Hermes Agent v0.23.5"
url: https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.5
source: hermes-agent-releases
published_at: 2026-11-28T03:20:13+00:00
fetched_at: 2026-11-29T03:14:13.423336+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Hermes Agent 的修補版，把約 338 個 PR 一次打包上線。 **What** v0.23.5 合併自 v0.23.4 以來約 338 個 PR，涵蓋 GitHub release（CLI 與安裝程式）、Microsoft Store、Docker 與 Hermes Cloud；期間共 1,262 個非 merge commit、1,146 個檔案變動（+57,989 / −5,346）。完整 release notes 將隨 v0.24.0 發布。"
key_points:
  - "把自 v0.23.4 以來約 338 個合併 PR 打包成穩定版（2026-11-27）"
  - "期間共 1,262 個非 merge commit、1,146 個檔案變動"
  - "CLI 執行 `hermes update` 更新；Docker 使用 nousresearch/hermes-agent:stable；完整 release notes 將於 v0.24.0 發布"
tags: [hermes-agent, patch-release, release-notes]
topics: [agents.frameworks]
importance: 2
novelty: 2
insight_quality: 1
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## Hermes Agent v0.23.5

Hermes Agent 的修補版，把約 338 個 PR 一次打包上線。

**What** v0.23.5 合併自 v0.23.4 以來約 338 個 PR，涵蓋 GitHub release（CLI 與安裝程式）、Microsoft Store、Docker 與 Hermes Cloud；期間共 1,262 個非 merge commit、1,146 個檔案變動（+57,989 / −5,346）。完整 release notes 將隨 v0.24.0 發布。

### 重點
- 把自 v0.23.4 以來約 338 個合併 PR 打包成穩定版（2026-11-27）
- 期間共 1,262 個非 merge commit、1,146 個檔案變動
- CLI 執行 `hermes update` 更新；Docker 使用 nousresearch/hermes-agent:stable；完整 release notes 將於 v0.24.0 發布

**原文：** [hermes-agent-releases](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.5)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Hermes Agent v0.23.5 
 Release Date: November 27, 2026 
 
 Patch release. This tag rolls up the ~338 PRs merged since v0.23.4 into a stable release for the GitHub release (CLI and installers), the Microsoft Store app, Docker and Hermes Cloud. Full curated notes for this window ship with v0.24.0. 
 

 About this release 
 Measured at commit a428f5344f77 , the window since v0.23.4 contains 1,262 non-merge commits across 1,146 changed files (+57,989 / −5,346), 338 merged PRs and 92 closed issues . 
 Also in the window, undocumented here on purpose: the CLI and TUI support the OSC 7577 program resume protocol, idle gateway chats compact in the background on every route, read_file tails with a negative offset and lists directories, search_files says when a content search is the whole answer, a bounded default-plugins preflight before the local gateway starts (Desktop, Docker and CLI), plugin OAuth entries that can pin their redirect URI, the Solstice provider moved to the stateless Interactions API, new plugin API surfaces (turn origin, how a session was created, cron scheduling, gateway silence helpers), the dashboard's "your dashboard is moving" notice, raw arrow keys working in the sessions and plugins pickers, and a long series of fixes that keep plugin work bound to the right profile when a profile is renamed, moved or removed. 
 Full curated release notes for this window ship with v0.24.0 , which will document everything from v0.23.0 onward — highlights, feature areas, and complete contributor credits. Nothing in this window is skipped. 
 Updating 
 
 Microsoft Store app: updates through the Store. 
 Desktop app installed from the installer (.exe / .dmg): no change in this release; it updates with the next bundled release. 
 CLI: hermes update , or re-run the installer one-liner. 
 Docker / Hermes Cloud: nousresearch/hermes-agent:stable (or :latest ). 
 
 Full Changelog : v0.23.4...v0.23.5

</details>
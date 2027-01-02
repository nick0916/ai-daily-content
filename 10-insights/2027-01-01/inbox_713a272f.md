---
id: inbox_713a272f
date: 2027-01-01
source_ref: "[[00-inbox/2027-01-01/0327-hermes-agent-releases-hermes-agent-v1-1-3-7877]]"
title: "Hermes Agent v1.1.3"
url: https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.3
source: hermes-agent-releases
published_at: 2027-01-01T19:26:41+00:00
fetched_at: 2027-01-02T03:36:20.743264+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Hermes Agent v1.1.3 是匯整 1,691 個 PR 的穩定補丁版，統一發布於桌面、CLI、Docker 等各通道。 **Why** 原文說明此版本為各通道的穩定版本，完整精選說明將隨 v1.2.0 發布。 **What** 新增 Marketplace 的 Agents 分頁（13 個可一鍵加入的 agent）與預設於本機執行的語音轉文字引擎 TinyASR（支援 75 種語言，模型約 35 MB）；已知問題是同一對話開在兩個視窗時，訊息可能暫時錯置，原文稱將於下一版修正。"
key_points:
  - "匯整 v1.1.2 以來 1,691 個已合併 PR，涵蓋 macOS/Windows/Linux 桌面 App、Microsoft Store、CLI、Docker 與 Hermes Cloud"
  - "Marketplace 新增 Agents 分頁，提供 13 個可加入的 agent，每個為獨立副本，routine 預設暫停"
  - "語音轉文字預設改為本機執行，TinyASR 支援 75 種語言，僅下載所選語言模型（約 35 MB）"
tags: [hermes-agent, release-notes, speech-to-text, agent-marketplace]
topics: [agents.frameworks, product_and_org.product]
importance: 3
novelty: 3
insight_quality: 2
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## Hermes Agent v1.1.3

Hermes Agent v1.1.3 是匯整 1,691 個 PR 的穩定補丁版，統一發布於桌面、CLI、Docker 等各通道。

**Why** 原文說明此版本為各通道的穩定版本，完整精選說明將隨 v1.2.0 發布。

**What** 新增 Marketplace 的 Agents 分頁（13 個可一鍵加入的 agent）與預設於本機執行的語音轉文字引擎 TinyASR（支援 75 種語言，模型約 35 MB）；已知問題是同一對話開在兩個視窗時，訊息可能暫時錯置，原文稱將於下一版修正。

### 重點
- 匯整 v1.1.2 以來 1,691 個已合併 PR，涵蓋 macOS/Windows/Linux 桌面 App、Microsoft Store、CLI、Docker 與 Hermes Cloud
- Marketplace 新增 Agents 分頁，提供 13 個可加入的 agent，每個為獨立副本，routine 預設暫停
- 語音轉文字預設改為本機執行，TinyASR 支援 75 種語言，僅下載所選語言模型（約 35 MB）

**原文：** [hermes-agent-releases](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.3)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Hermes Agent v1.1.3 
 Release Date: January 1, 2027 
 
 Patch release. This tag rolls up the 1,691 PRs merged since v1.1.2 into a stable release for every channel: the desktop apps (macOS .dmg/.zip, Windows installers, Linux AppImages), the Microsoft Store app, the CLI, Docker and Hermes Cloud. Full curated notes for this window ship with v1.2.0. 
 

 Desktop downloads 
 
 
 
 Platform 
 Installer 
 
 
 
 
 macOS · Apple Silicon 
 Download 
 
 
 Windows · Universal 
 Download 
 
 
 Windows · x64 
 Download 
 
 
 Windows · ARM64 
 Download 
 
 
 Linux · x64 
 Download 
 
 
 Linux · ARM64 
 Download 
 
 
 

 Highlights 
 
 Add ready-made agents from the new Agents tab in the Marketplace. Browse 13 agents, such as a study coach, an inbox manager or a game studio, and add one in a click. Each is your own separate copy with its own chats and settings. Routines arrive paused, your model key is copied only if you choose to, and updates show what changes first. ( #178486 ) 
 Speech-to-text now runs on your own computer by default. The new engine, TinyASR, detects 75 languages and downloads only the model your language needs (about 35 MB). Setups that Hermes had pointed at the Nous subscription by itself move over too; a speech engine you picked yourself stays. ( #180057 , #181372 ) 
 Create a routine by typing what should happen and when. ( #180614 ) 
 Keep favorites, collections and saved searches in the Library. ( #179949 ) 
 Sign in through popups and open new tabs in the in-app Browser. ( #179692 ) 
 
 About this release 
 Measured at commit 2973acab88a1 , the window since v1.1.2 contains 6,212 non-merge commits across 8,577 changed files (+579,095 / −110,029), 1,691 merged PRs and 1,715 closed issues . 
 Also in the window: a Mail page in Desktop and /mail in the CLI and TUI; dictation that fills the message bar with the waveform, Stop and Send; an Inbox that shows each routine once, with unread filtering and archive; a button to choose a model for one chat; math shown as symbols in the terminal; macOS updates that download only the changed parts; faster plugin installs; and voice notes that keep working after OpenAI shuts down whisper-1 in February. 
 Full curated release notes for this window ship with v1.2.0 , covering everything since v1.1.0, including highlights and contributor credits. 
 Known issue: with the same chat open in two windows, a message sent from the other window can appear below your newer one for a moment, or its reply can show twice for a few seconds. It corrects itself and nothing is lost. Fixed for the next release. ( #181633 ) 
 Updating 
 
 CLI: Run hermes update or re-run the installer. 
 Docker / Hermes Cloud: Pull nousresearch/hermes-agent:stable (or :latest ) and recreate the container. 
 Desktop: Use the in-app updater or download a build above. Microsoft Store installs update through the Store. 
 
 Full Changelog: v1.1.2...v1.1.3 
 Note Published with auto-waived test: Full CI pipeline / Desktop core E2E / Desktop core E2E (Linux, 1/10) (failed in the release run ; accepted at publish) 
Published with auto-waived test: Full CI pipeline / Desktop core E2E / Desktop core E2E (Linux, 3/10) (failed in the release run ; accepted at publish) 
Published with auto-waived test: Full CI pipeline / Desktop core E2E / Desktop core E2E (Linux, 4/10) (failed in the release run ; accepted at publish) 
Published with auto-waived test: Full CI pipeline / Desktop core E2E / Desktop core E2E (Linux, 6/10) (failed in the release run ; accepted at publish) 
Published with auto-waived test: Full CI pipeline / Desktop core E2E / Desktop core E2E (Linux, 7/10) (failed in the release run ; accepted at publish) 
Published with auto-waived test: Full CI pipeline / Desktop core E2E / Desktop core E2E (Linux, 8/10) (failed in the release run ; accepted at publish) 
Published with auto-waived test: Full CI pipeline / Desktop core E2E / Desktop core E2E (Linux, 9/10) (failed in the release run ; accepted at publish) 
Published with auto-waived test: Full CI pipeline / Python tests / e2e (2/5) (failed in the release run ; accepted at publish)

</details>
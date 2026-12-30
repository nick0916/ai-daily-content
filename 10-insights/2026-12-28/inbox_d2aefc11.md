---
id: inbox_d2aefc11
date: 2026-12-28
source_ref: "[[00-inbox/2026-12-28/1319-hermes-agent-releases-hermes-agent-v1-1-2-b071]]"
title: "Hermes Agent v1.1.2"
url: https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2
source: hermes-agent-releases
published_at: 2026-12-28T02:40:07+00:00
fetched_at: 2026-12-29T13:56:21.249572+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Hermes Agent 的穩定修補版，彙整自 v1.1.1 以來 343 個已合併 PR，覆蓋桌面、CLI、Docker 與 Hermes Cloud 各通道。 **What** 本版試行一項新功能：任務適合重複時，Hermes 會顯示一張提議排程重複執行的卡片，未經允許不會儲存，每個對話最多一次，輸入下一則訊息即關閉；僅新安裝且分享使用指標的用戶中約一半會看到，既有安裝與通訊軟體不受影響。已知問題：瀏覽器版中從其他機器開啟的對話，會連回提供服務的 Hermes（已列為下版修正）。"
key_points:
  - "本版為 343 個已合併 PR、1,128 個非 merge commit 的彙整，完整策展版說明將隨 v1.2.0 發布"
  - "試行的重複任務提議：僅新安裝且分享使用指標者的一半會看到，既有安裝與通訊軟體不參與"
  - "已知問題：瀏覽器版他機對話會連回服務的 Hermes（#177635），對話仍可正常使用"
tags: [hermes-agent, patch-release, desktop-app, scheduling, trial-feature]
topics: [agents.frameworks, product_and_org.product]
importance: 2
novelty: 2
insight_quality: 1
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## Hermes Agent v1.1.2

Hermes Agent 的穩定修補版，彙整自 v1.1.1 以來 343 個已合併 PR，覆蓋桌面、CLI、Docker 與 Hermes Cloud 各通道。

**What** 本版試行一項新功能：任務適合重複時，Hermes 會顯示一張提議排程重複執行的卡片，未經允許不會儲存，每個對話最多一次，輸入下一則訊息即關閉；僅新安裝且分享使用指標的用戶中約一半會看到，既有安裝與通訊軟體不受影響。已知問題：瀏覽器版中從其他機器開啟的對話，會連回提供服務的 Hermes（已列為下版修正）。

### 重點
- 本版為 343 個已合併 PR、1,128 個非 merge commit 的彙整，完整策展版說明將隨 v1.2.0 發布
- 試行的重複任務提議：僅新安裝且分享使用指標者的一半會看到，既有安裝與通訊軟體不參與
- 已知問題：瀏覽器版他機對話會連回服務的 Hermes（#177635），對話仍可正常使用

**原文：** [hermes-agent-releases](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Hermes Agent v1.1.2 
 Release Date: December 27, 2026 
 
 Patch release. This tag rolls up the 343 PRs merged since v1.1.1 into a stable release for every channel: the desktop apps (macOS .dmg/.zip, Windows installers, Linux AppImages), the Microsoft Store app, the CLI, Docker and Hermes Cloud. Full curated notes for this window ship with v1.2.0. 
 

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
 
 
 

 New: an offer to repeat a finished task 
 After a task that makes sense to repeat, Hermes can show one card offering to run it on a schedule. Nothing is saved unless you allow it, a chat gets at most one offer, and typing your next message dismisses the card. 
 This is a trial. Only new installs that share usage metrics take part, and half of them see the offer. Existing installs and messaging apps do not. ( #176049 , #176381 , #176407 ) 
 About this release 
 Measured at commit d8778557d325 , the window since v1.1.1 contains 1,128 non-merge commits across 2,583 changed files (+144,361 / −38,416), 343 merged PRs and 169 closed issues . 
 Also in the window: version history for files in Desktop with preview, compare and restore; Show in Explorer on files the agent displays; group chats across machines with no setup; saved SSH machines on Windows hosts; a review dialog for pending memory changes; the change drawn on approval cards for guarded file writes; wrapped long lines in text and Markdown previews; a finished badge that shows sooner for bots on other machines; an opt-in fallback when a Nous plan limit is hit; many speed improvements for long chats, chat switching and busy gateways; and a large batch of new plugin-catalog entries. 
 Full curated release notes for this window ship with v1.2.0 , covering everything since v1.1.0, including highlights and contributor credits. 
 Known issue: in the browser version, a chat from another machine opened in its own window also connects back to the Hermes that served it. The chat works. Fixed for the next release. ( #177635 ) 
 Updating 
 
 CLI: Run hermes update or re-run the installer. 
 Docker / Hermes Cloud: Pull nousresearch/hermes-agent:stable (or :latest ) and recreate the container. 
 Desktop: Use the in-app updater or download a build above. Microsoft Store installs update through the Store. 
 
 Full Changelog: v1.1.1...v1.1.2 
 Note Published with auto-waived test: Full CI pipeline / Desktop core E2E / Desktop core E2E (Linux, 9/10) (failed in the release run ; accepted at publish) 
Published with auto-waived test: Full CI pipeline / OS-specific tests / Windows install + update E2E / Windows install.ps1 + hermes update E2E (test_upgrade_over_old_gateway.py 1/2 elevated) (failed in the release run ; accepted at publish) 
Published with auto-waived test: Install and update E2E / windows: installer-script+desktop -> open-app-update (HEAD -> NEXT) / e2e (failed in the release run ; accepted at publish)

</details>
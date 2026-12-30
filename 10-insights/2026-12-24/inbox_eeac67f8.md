---
id: inbox_eeac67f8
date: 2026-12-24
source_ref: "[[00-inbox/2026-12-24/1319-hermes-agent-releases-hermes-agent-v1-1-1-dcea]]"
title: "Hermes Agent v1.1.1"
url: https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1
source: hermes-agent-releases
published_at: 2026-12-24T20:49:16+00:00
fetched_at: 2026-12-29T13:56:21.254845+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Hermes Agent v1.1.1 修正行動版在 v1.1.0 gateway 上的登入問題，Android 登入失敗，iOS 在首個 access token 過期後卡住。 **Why** v1.1.0 在登入與刷新回應中新增了 login id，但已發布的行動版無法讀取。 **How** login id 改由回應 header 回傳；桌面版 v1.1.0 仍收到它預期的格式，因此 gateway 更新後不會登出。 **What** 更新 gateway 至 v1.1.1 即可，已安裝的行動 app 免更新即可恢復；同批另含 45 個 PR，包括 subagent 滾動排隊與花費上限、瀏覽器 profile 選擇，以及 Linux AppImage 回滾保護。"
key_points:
  - "修正方式：login id 改由 response header 回傳，桌面版仍收到原格式"
  - "使用者只需更新 gateway 到 v1.1.1，行動 app 免更新"
  - "已知邊緣案例：經會替換 User-Agent 的 proxy 建立的 gateway 對連線，可能在下次 refresh 遺失 login id，需重新登入"
tags: [mobile, authentication, api-compatibility, hotfix, hermes-agent]
topics: [agents.frameworks, security]
importance: 2
novelty: 1
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## Hermes Agent v1.1.1

Hermes Agent v1.1.1 修正行動版在 v1.1.0 gateway 上的登入問題，Android 登入失敗，iOS 在首個 access token 過期後卡住。

**Why** v1.1.0 在登入與刷新回應中新增了 login id，但已發布的行動版無法讀取。

**How** login id 改由回應 header 回傳；桌面版 v1.1.0 仍收到它預期的格式，因此 gateway 更新後不會登出。

**What** 更新 gateway 至 v1.1.1 即可，已安裝的行動 app 免更新即可恢復；同批另含 45 個 PR，包括 subagent 滾動排隊與花費上限、瀏覽器 profile 選擇，以及 Linux AppImage 回滾保護。

### 重點
- 修正方式：login id 改由 response header 回傳，桌面版仍收到原格式
- 使用者只需更新 gateway 到 v1.1.1，行動 app 免更新
- 已知邊緣案例：經會替換 User-Agent 的 proxy 建立的 gateway 對連線，可能在下次 refresh 遺失 login id，需重新登入

**原文：** [hermes-agent-releases](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Hermes Agent v1.1.1 
 Release Date: December 24, 2026 
 
 Patch release. It fixes sign-in for the Hermes Mobile apps against a v1.1.0 gateway, and rolls up the 45 PRs merged since v1.1.0 for every channel: the desktop apps (macOS .dmg/.zip, Windows installers, Linux AppImages), the Microsoft Store app, the CLI, Docker and Hermes Cloud. Full curated notes for this window ship with v1.2.0. 
 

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
 
 
 

 Mobile sign-in fix 
 Who was affected: anyone using the released Hermes Mobile apps with a gateway on v1.1.0. Android failed at sign-in, and iOS got stuck once its first access token expired. 
 What to do: update the gateway to v1.1.1. Installed mobile apps then work again without an app update. 
 v1.1.0 added a login id to the sign-in and refresh responses that released mobile apps could not read. The id now comes back in a response header instead. Desktop v1.1.0 still gets the copy it expects, so it stays signed in when the gateway is updated. ( #175946 ) 
 Known edge case: a gateway-to-gateway connection that signed in before this update, through a proxy that replaces its User-Agent, can lose its stored login id at the next refresh. Its own access keeps working. If Desktop then asks you to sign in again, or a sign-out does not reach the remote gateway, sign that connection in again. 
 Thanks to @Felskiiz , who wrote the first fix and confirmed it on an iPhone, and to @mjharavind , @Bounty13 , @Oxyaxion and @whyyagswhy for reporting, tracing and reviewing it. 
 About this release 
 Measured at commit 4f19896848cf , the window since v1.1.0 contains 275 non-merge commits across 604 changed files (+46,447 / −4,354), 45 merged PRs and 30 closed issues . 
 Also in the window: large subagent fan-outs that queue in a rolling window with a spend ceiling, a choice of browser and profile for real-profile browsing, video and audio files that stay available on later turns, a Desktop view that explains prompt-cache misses, filtering group chat agents by machine, find and select-all inside Desktop file previews, and rollback protection for Linux AppImage updates. 
 Full curated release notes for this window ship with v1.2.0 , covering everything since v1.1.0, including highlights and contributor credits. 
 Updating 
 
 CLI: Run hermes update or re-run the installer. 
 Docker / Hermes Cloud: Pull nousresearch/hermes-agent:stable (or :latest ) and recreate the container. 
 Desktop: Use the in-app updater or download a build above. Microsoft Store installs update through the Store. 
 
 Full Changelog: v1.1.0...v1.1.1

</details>
---
id: inbox_9a79d072
date: 2026-12-24
source_ref: "[[00-inbox/2026-12-24/0340-claude-code-releases-v2-1-358-4d23]]"
title: "v2.1.358"
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.358
source: claude-code-releases
published_at: 2026-12-24T03:55:01+00:00
fetched_at: 2026-12-30T03:44:27.629630+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Claude Code 讓 Windows 上的 auto mode 能判斷目標沒寫明的 rm 指令，不再一律詢問或拒絕。 **How** 在 Git Bash 中，對 `cd out && rm -rf *` 這類目標未明寫的 rm 指令做檢查。 **What** Claude Code v2.1.358 只有這一項變更：改善 Windows auto mode 對 Git Bash 中 rm 指令的處理。"
key_points:
  - "Claude Code v2.1.358 僅一項更新，針對 Windows 的 auto mode"
  - "在 Git Bash 中，目標未明寫的 rm（如 `cd out && rm -rf *`）改為先檢查，而非直接詢問或拒絕"
tags: [claude-code, auto-mode, windows, git-bash, release]
topics: [agents.coding_agents]
importance: 2
novelty: 2
insight_quality: 1
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## v2.1.358

Claude Code 讓 Windows 上的 auto mode 能判斷目標沒寫明的 rm 指令，不再一律詢問或拒絕。

**How** 在 Git Bash 中，對 `cd out && rm -rf *` 這類目標未明寫的 rm 指令做檢查。

**What** Claude Code v2.1.358 只有這一項變更：改善 Windows auto mode 對 Git Bash 中 rm 指令的處理。

### 重點
- Claude Code v2.1.358 僅一項更新，針對 Windows 的 auto mode
- 在 Git Bash 中，目標未明寫的 rm（如 `cd out && rm -rf *`）改為先檢查，而非直接詢問或拒絕

**原文：** [claude-code-releases](https://github.com/anthropics/claude-code/releases/tag/v2.1.358)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

What's changed 
 
 Windows: Improved auto mode to check an rm in Git Bash whose target isn't written out, such as cd out && rm -rf * , instead of asking or refusing

</details>
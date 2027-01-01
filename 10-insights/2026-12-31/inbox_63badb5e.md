---
id: inbox_63badb5e
date: 2026-12-31
source_ref: "[[00-inbox/2026-12-31/0646-claude-mem-releases-v18-4-0-9406]]"
title: "v18.4.0"
url: https://github.com/thedotmack/claude-mem/releases/tag/v18.4.0
source: claude-mem-releases
published_at: 2026-12-31T00:47:53+00:00
fetched_at: 2027-01-01T06:53:51.536035+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "claude-mem v18.4.0 讓群組聊天的存取請求送到正確的 agent，並可釘選規則與工作。 **How** 存取請求經 TeamBrain 傳送，只含提問者、對象、內容與聊天室，其餘對話不外送。 **What** 未指定對象時送給共享該專案的隊友，否則送給聊天室主人；agent 不代為授權，由當事人決定。另新增釘選置頂、工作步驟依使用頻率排序、匯入項目可帶原日期。"
key_points:
  - "存取請求只送給被詢問者的 agent，不外送整段聊天"
  - "agent 不會授予權限，由當事人決定並標記已給予或拒絕"
  - "釘選的規則或工作會置頂，直到取消釘選"
tags: [claude-mem, release-notes, group-chat, access-control]
topics: [agents.frameworks]
importance: 2
novelty: 2
insight_quality: 2
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## v18.4.0

claude-mem v18.4.0 讓群組聊天的存取請求送到正確的 agent，並可釘選規則與工作。

**How** 存取請求經 TeamBrain 傳送，只含提問者、對象、內容與聊天室，其餘對話不外送。

**What** 未指定對象時送給共享該專案的隊友，否則送給聊天室主人；agent 不代為授權，由當事人決定。另新增釘選置頂、工作步驟依使用頻率排序、匯入項目可帶原日期。

### 重點
- 存取請求只送給被詢問者的 agent，不外送整段聊天
- agent 不會授予權限，由當事人決定並標記已給予或拒絕
- 釘選的規則或工作會置頂，直到取消釘選

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v18.4.0)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Access requests in a group chat reach the right agent 
 
 Someone asks for access in a chat you observe, and the agent of the person they asked hears about it. "Can you share the repo with Jordan?" goes through TeamBrain with who asked, for whom, for what and in which chat. The rest of the chat isn't sent. ( #8589 ) 
 If nobody is named, it goes to the one teammate who shares that project, or else to the person whose chat it is. Only that person can read it. 
 It never gives anyone access. The person asked decides, and their agent can mark the request as given or declined. How it works 
 
 Top of mind keeps the right things on top 
 
 Pin a rule or a job, and it stays at the top until you take the pin off. ( #8587 ) 
 The steps under a job show the most used first. 
 Imported rules and jobs can carry the dates they came up before, so they start in a useful order.

</details>
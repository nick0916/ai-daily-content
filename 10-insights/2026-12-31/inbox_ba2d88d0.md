---
id: inbox_ba2d88d0
date: 2026-12-31
source_ref: "[[00-inbox/2026-12-31/0647-hackernews-claude-sift-beacon-evidence-5fb5]]"
title: "Claude Sift Beacon Evidence"
url: https://github.com/DavidBellamy/claude-sift-beacon-evidence
source: hackernews
published_at: 2026-12-31T16:22:24+00:00
fetched_at: 2027-01-01T06:51:14.486500+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "有人整理證據，指 Claude Desktop 把聊天標題以明文送到第三方追蹤服務 Sift。 **What** 依 HN 內容引用的報導，Claude Desktop 透過偽裝的子網域把明文聊天標題傳給第三方 Sift；Anthropic 支援文章的標題稱聊天標題與位置資料「被誤傳」給詐欺防範服務商。證據收在 GitHub repo DavidBellamy/claude-sift-beacon-evidence。原文未提供影響範圍或修復時程。"
key_points:
  - "Claude Desktop 經由偽裝的子網域，把明文聊天標題送到第三方 Sift（依 Tom's Hardware 報導標題）"
  - "Anthropic 支援文章標題稱聊天標題與位置資料被誤傳給詐欺防範服務商"
  - "證據集中在 GitHub repo DavidBellamy/claude-sift-beacon-evidence"
tags: [claude-desktop, privacy, sift, data-leak, telemetry]
topics: [security, product_and_org.product]
importance: 4
novelty: 4
insight_quality: 2
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## Claude Sift Beacon Evidence

有人整理證據，指 Claude Desktop 把聊天標題以明文送到第三方追蹤服務 Sift。

**What** 依 HN 內容引用的報導，Claude Desktop 透過偽裝的子網域把明文聊天標題傳給第三方 Sift；Anthropic 支援文章的標題稱聊天標題與位置資料「被誤傳」給詐欺防範服務商。證據收在 GitHub repo DavidBellamy/claude-sift-beacon-evidence。原文未提供影響範圍或修復時程。

### 重點
- Claude Desktop 經由偽裝的子網域，把明文聊天標題送到第三方 Sift（依 Tom's Hardware 報導標題）
- Anthropic 支援文章標題稱聊天標題與位置資料被誤傳給詐欺防範服務商
- 證據集中在 GitHub repo DavidBellamy/claude-sift-beacon-evidence

**原文：** [hackernews](https://github.com/DavidBellamy/claude-sift-beacon-evidence)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

https://x.com/DavidRBellamy/status/2138458339247833340 Claude Desktop sent plaintext chat titles to third-party tracker Sift through a cloaked subdomain : https://www.tomshardware.com/tech-industry/cyber-security/cl... Chat titles and location data erroneously shared with fraud prevention provider : https://support.claude.com/en/articles/19350237-chat-titles-...

</details>
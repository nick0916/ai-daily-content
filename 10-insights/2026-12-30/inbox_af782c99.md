---
id: inbox_af782c99
date: 2026-12-30
source_ref: "[[00-inbox/.../inbox_af782c99]]"
title: "Article: When Swift Actors Are Not Enough: Preventing Stale Results and Cancellation Races"
url: https://www.infoq.com/articles/swift-concurrency-stale-results-cancellation-races/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: infoq-main
published_at: 2026-12-30T09:00:00+00:00
fetched_at: 2026-12-31T00:32:13.415906+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Swift 的 actor 只保證資料不會同時被改，卻不保證過期的回應不會蓋掉最新的畫面狀態。 **Why** 共用的網路請求與晚到的回應，會讓 UI 狀態出錯，光靠 actor isolation 與 Sendable 無法避免。 **How** 用「擁有權」與「取消」管理一個操作的生命週期，再以「提交權限」（commit authority）判斷結果對目前的請求與 session 是否仍有效。 **What** Abhishek Gang Deb 在 InfoQ 的文章，探討預防過期結果（stale results）與取消競態（cancellation races）的設計方式。"
key_points:
  - "actor isolation 與 Sendable 不足以保證 UI 狀態正確"
  - "擁有權與取消機制決定一個操作的生命週期"
  - "提交權限（commit authority）決定結果對當前請求與 session 是否仍有效，才能寫回狀態"
tags: [swift, concurrency, actors, race-condition, ios]
topics: [engineering.architecture]
importance: 2
novelty: 3
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## Article: When Swift Actors Are Not Enough: Preventing Stale Results and Cancellation Races

Swift 的 actor 只保證資料不會同時被改，卻不保證過期的回應不會蓋掉最新的畫面狀態。

**Why** 共用的網路請求與晚到的回應，會讓 UI 狀態出錯，光靠 actor isolation 與 Sendable 無法避免。

**How** 用「擁有權」與「取消」管理一個操作的生命週期，再以「提交權限」（commit authority）判斷結果對目前的請求與 session 是否仍有效。

**What** Abhishek Gang Deb 在 InfoQ 的文章，探討預防過期結果（stale results）與取消競態（cancellation races）的設計方式。

### 重點
- actor isolation 與 Sendable 不足以保證 UI 狀態正確
- 擁有權與取消機制決定一個操作的生命週期
- 提交權限（commit authority）決定結果對當前請求與 session 是否仍有效，才能寫回狀態

**原文：** [infoq-main](https://www.infoq.com/articles/swift-concurrency-stale-results-cancellation-races/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

# Article: When Swift Actors Are Not Enough: Preventing Stale Results and Cancellation Races

In this article, we will examine how to manage asynchronous state update involving shared network requests and late responses. We will explore why actor isolation and Sendable alone cannot guarantee correct UI state and how ownership and cancellation govern an operation’s lifetime, while commit authority determines whether its result is still valid for the current request and session. By Abhishek Gang Deb

</details>
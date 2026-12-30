---
id: inbox_6a6420b1
date: 2026-12-03
source_ref: "[[00-inbox/2026-12-03/1319-substack-bytebytego-workflows-and-durable-execution-beyond-r-7275]]"
title: "Workflows and Durable Execution: Beyond Request-Response"
url: https://blog.bytebytego.com/p/workflows-and-durable-execution-beyond
source: substack-bytebytego
published_at: 2026-12-03T16:30:44+00:00
fetched_at: 2026-12-29T13:39:15.873428+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "解釋為什麼長時間執行的流程不能只靠「請求—回應」，必須有能撐過連線中斷與伺服器重啟的機制。 **Why** 匯出大型檔案、跨多個服務開通客戶帳號這類流程可能要跑好幾分鐘，原始 HTTP 連線關閉或處理它的伺服器重啟後，流程仍必須繼續。 **What** ByteByteGo 的文章，摘錄內容僅列出大綱：最簡單的 workflow、用 state machine 簡化 workflow、當機後如何繼續、如何處理重複請求、復原如何發生、人在 workflow 中的角色、orchestration 與 choreography。內文在摘錄處截斷，細節無法確認。"
key_points:
  - "長流程範例：匯出大型檔案（數分鐘）、跨多服務的客戶帳號建立"
  - "這類流程需在 HTTP 連線關閉或伺服器重啟後繼續執行，即 durable execution 的動機"
  - "大綱涵蓋 state machine、crash 後繼續、重複處理（去重）、recovery、人工介入、orchestration vs choreography"
tags: [durable-execution, workflow, state-machine, distributed-systems, orchestration]
topics: [engineering.architecture]
importance: 2
novelty: 2
insight_quality: 2
insight_type: none
deep_dive_candidate: false
deep_dive_approved: false
---

## Workflows and Durable Execution: Beyond Request-Response

解釋為什麼長時間執行的流程不能只靠「請求—回應」，必須有能撐過連線中斷與伺服器重啟的機制。

**Why** 匯出大型檔案、跨多個服務開通客戶帳號這類流程可能要跑好幾分鐘，原始 HTTP 連線關閉或處理它的伺服器重啟後，流程仍必須繼續。

**What** ByteByteGo 的文章，摘錄內容僅列出大綱：最簡單的 workflow、用 state machine 簡化 workflow、當機後如何繼續、如何處理重複請求、復原如何發生、人在 workflow 中的角色、orchestration 與 choreography。內文在摘錄處截斷，細節無法確認。

### 重點
- 長流程範例：匯出大型檔案（數分鐘）、跨多服務的客戶帳號建立
- 這類流程需在 HTTP 連線關閉或伺服器重啟後繼續執行，即 durable execution 的動機
- 大綱涵蓋 state machine、crash 後繼續、重複處理（去重）、recovery、人工介入、orchestration vs choreography

**原文：** [substack-bytebytego](https://blog.bytebytego.com/p/workflows-and-durable-execution-beyond)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Most applications start things with a similar pattern. A client system makes a request, a server does some work, and returns a response. Opening a product page on an e-commerce website or updating the display name on your social media profile both fit this pattern. In this pattern, the work typically finishes quickly. But there are many other processes that have a much longer life. For example, generating a large file for export might take several minutes. Or the process of setting up a customer account might involve several services. These types of processes must continue even after the original HTTP connection is closed or the server handling it gets restarted. In this article, we’ll look at these types of processes in detail. They typically involve workflows and durable execution principles. Here’s what we’ll cover: The common approach The simplest workflow How state machines make workflows easier How workflows can continue after a crash How to deal with duplicates How recovery happens in workflows The role of a person in a workflow Workflow orchestration or choreography The Common Approach 
 
 
 Read more

</details>
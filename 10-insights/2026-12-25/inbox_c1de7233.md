---
id: inbox_c1de7233
date: 2026-12-25
source_ref: "[[00-inbox/2026-12-25/1319-claude-mem-releases-v17-20-7-43d6]]"
title: "v17.20.7"
url: https://github.com/thedotmack/claude-mem/releases/tag/v17.20.7
source: claude-mem-releases
published_at: 2026-12-25T20:12:09+00:00
fetched_at: 2026-12-29T13:56:56.275412+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "長回合中事件存檔不再因逐列掃描而拖慢 worker。 **Why** 一個 turn 有數萬事件（例如一個 prompt 跑很多 subagent）時，每新增一筆事件都會讀取該回合既有的所有列，worker 因此停止回應並略過事件。 **How** 為這個查詢加上索引，索引在更新後第一次存事件時建立一次。 **What** claude-mem v17.20.7 發布；70,000 列的回合中，單筆事件存檔從 155 ms 降到 0.16 ms；在 2 GB 測試資料庫上建立索引約需一秒。問題由 @Mingbling1 在 #8123 回報並診斷。"
key_points:
  - "回合中有 70,000 列時，單筆事件存檔從 155 ms 降到 0.16 ms（#8124）"
  - "問題根因是每新增一筆事件都讀取該回合既有的所有列，事件多時 worker 停止回應並略過事件"
  - "索引在更新後第一次存事件時建立一次，2 GB 測試資料庫上約需一秒"
tags: [database-indexing, performance, claude-mem, subagents]
topics: [engineering.architecture, agents.coding_agents]
importance: 2
novelty: 2
insight_quality: 4
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## v17.20.7

長回合中事件存檔不再因逐列掃描而拖慢 worker。

**Why** 一個 turn 有數萬事件（例如一個 prompt 跑很多 subagent）時，每新增一筆事件都會讀取該回合既有的所有列，worker 因此停止回應並略過事件。

**How** 為這個查詢加上索引，索引在更新後第一次存事件時建立一次。

**What** claude-mem v17.20.7 發布；70,000 列的回合中，單筆事件存檔從 155 ms 降到 0.16 ms；在 2 GB 測試資料庫上建立索引約需一秒。問題由 @Mingbling1 在 #8123 回報並診斷。

### 重點
- 回合中有 70,000 列時，單筆事件存檔從 155 ms 降到 0.16 ms（#8124）
- 問題根因是每新增一筆事件都讀取該回合既有的所有列，事件多時 worker 停止回應並略過事件
- 索引在更新後第一次存事件時建立一次，2 GB 測試資料庫上約需一秒

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.7)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Long turns no longer stall the worker 
 
 Saving an event stays fast however long the turn gets. claude-mem keeps a searchable archive of each turn, and adding one event read every row the turn already had. In a turn with tens of thousands of events, such as one prompt running many subagents, the worker stopped answering and events were skipped. The archive now has an index for that lookup: with 70,000 rows in the turn, one event takes 0.16 ms instead of 155 ms. ( #8124 , reported and diagnosed by @Mingbling1 in #8123 ) 
 The index is built once, on the first event saved after updating. That took about a second on a 2 GB test database.

</details>
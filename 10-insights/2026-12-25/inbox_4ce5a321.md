---
id: inbox_4ce5a321
date: 2026-12-25
source_ref: "[[00-inbox/2026-12-25/1319-claude-mem-releases-v17-20-8-273e]]"
title: "v17.20.8"
url: https://github.com/thedotmack/claude-mem/releases/tag/v17.20.8
source: claude-mem-releases
published_at: 2026-12-25T21:58:09+00:00
fetched_at: 2026-12-29T13:56:56.274446+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "卡住的 worker 結束後會立即啟動替代者，不再靜默停擺。 **Why** 原本結束卡住的 worker 後，誤把剛殺掉的 worker 當成運行中，因此沒有啟動新的，直到其他動作觸發才恢復存檔。 **How** 替換流程修正為結束後立即啟動新 worker。 **What** claude-mem v17.20.8 發布；同版也修正 Codex subagent 重啟後工具呼叫回到原專案的問題、Codex turn 的模型紀錄，以及無資料夾 app（如 ODS）的工具紀錄歸屬，並讓 observer gaps --session 遵守專案與時間篩選。"
key_points:
  - "結束卡住的 worker 後，原本誤把剛殺掉的 worker 當成運行中，沒有啟動新的，導致事件存檔中斷（#8131，由 @Mingbling1 在 #8128 回報並追查）"
  - "Codex subagent 重啟後，工具呼叫維持在它移入的專案，不再回到原本啟動的專案（#8130）"
  - "ODS 等不需資料夾的 app 工具紀錄，改存到 session 啟動時指定的專案，不再歸為 unknown（#8126）"
tags: [claude-mem, worker-recovery, codex, release-notes]
topics: [agents.coding_agents]
importance: 2
novelty: 1
insight_quality: 2
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## v17.20.8

卡住的 worker 結束後會立即啟動替代者，不再靜默停擺。

**Why** 原本結束卡住的 worker 後，誤把剛殺掉的 worker 當成運行中，因此沒有啟動新的，直到其他動作觸發才恢復存檔。

**How** 替換流程修正為結束後立即啟動新 worker。

**What** claude-mem v17.20.8 發布；同版也修正 Codex subagent 重啟後工具呼叫回到原專案的問題、Codex turn 的模型紀錄，以及無資料夾 app（如 ODS）的工具紀錄歸屬，並讓 observer gaps --session 遵守專案與時間篩選。

### 重點
- 結束卡住的 worker 後，原本誤把剛殺掉的 worker 當成運行中，沒有啟動新的，導致事件存檔中斷（#8131，由 @Mingbling1 在 #8128 回報並追查）
- Codex subagent 重啟後，工具呼叫維持在它移入的專案，不再回到原本啟動的專案（#8130）
- ODS 等不需資料夾的 app 工具紀錄，改存到 session 啟動時指定的專案，不再歸為 unknown（#8126）

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.8)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

A stuck worker is replaced right away 
 
 claude-mem no longer goes quiet after it ends a stuck worker. It ended the worker, then took the one it had just killed for a running worker and didn't start a new one. Nothing was saved until something else started a worker. The replacement now starts straight away. ( #8131 , reported and traced by @Mingbling1 in #8128 ) 
 
 Codex 
 
 After a restart, a Codex subagent's tool calls stay with the project it had moved to, instead of going back to the one it started in. ( #8130 by @wufei-png ) 
 Codex turns now record which model you were using even when Codex hands over the answer directly, and claude-mem reads far less of the transcript to find it. ( #8127 by @wufei-png ) 
 
 Right project, right filters 
 
 Tools from apps that work without a folder, such as ODS, are saved under the project named when the session started, not under unknown . Records saved earlier don't move. ( #8126 by @wufei-png ) 
 observer gaps --session now respects the project and start-time filters. ( #8125 by @wufei-png )

</details>
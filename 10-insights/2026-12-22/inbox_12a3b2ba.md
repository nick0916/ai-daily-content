---
id: inbox_12a3b2ba
date: 2026-12-22
source_ref: "[[00-inbox/2026-12-22/1318-simon-willison-using-opentelemetry-traces-in-datasette-8d14]]"
title: "Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)"
url: https://simonwillison.net/2026/Dec/22/opentelemetry-traces/
source: simon-willison
published_at: 2026-12-22T23:58:27+00:00
fetched_at: 2026-12-29T13:32:03.533383+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用 OpenTelemetry 追蹤找出慢查詢的原因，再靠加索引修好。 **Why** 儀表板在大量資料下變慢時，難以憑感覺判斷是哪一段 SQL 拖累。 **How** 啟用 Datasette 的 OpenTelemetry 支援，用 trace 定位慢速 SQL 查詢，再以索引優化。 **What** Datasette Advent 第 22 天影片，Alex Garcia 在 700 萬筆航班資料的儀表板上示範。涉及三個他開發的外掛：datasette-otel-viewer（本機除錯 trace）、datasette-otel-otlp-exporter（送到 OTLP 端點）、datasette-otel-file-exporter（匯出成 JSON 或 Parquet，存本機或 S3）。"
key_points:
  - "示範情境：700 萬筆航班資料的儀表板，用 trace 找出慢 SQL 後以索引修復"
  - "datasette-otel-viewer 用於本機除錯 trace"
  - "datasette-otel-otlp-exporter 送往 OTLP 端點；datasette-otel-file-exporter 匯出 JSON/Parquet 至本機或 S3"
tags: [datasette, opentelemetry, sql-performance, observability, alex-garcia]
topics: [engineering.architecture]
importance: 2
novelty: 2
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)

用 OpenTelemetry 追蹤找出慢查詢的原因，再靠加索引修好。

**Why** 儀表板在大量資料下變慢時，難以憑感覺判斷是哪一段 SQL 拖累。

**How** 啟用 Datasette 的 OpenTelemetry 支援，用 trace 定位慢速 SQL 查詢，再以索引優化。

**What** Datasette Advent 第 22 天影片，Alex Garcia 在 700 萬筆航班資料的儀表板上示範。涉及三個他開發的外掛：datasette-otel-viewer（本機除錯 trace）、datasette-otel-otlp-exporter（送到 OTLP 端點）、datasette-otel-file-exporter（匯出成 JSON 或 Parquet，存本機或 S3）。

### 重點
- 示範情境：700 萬筆航班資料的儀表板，用 trace 找出慢 SQL 後以索引修復
- datasette-otel-viewer 用於本機除錯 trace
- datasette-otel-otlp-exporter 送往 OTLP 端點；datasette-otel-file-exporter 匯出 JSON/Parquet 至本機或 S3

**原文：** [simon-willison](https://simonwillison.net/2026/Dec/22/opentelemetry-traces/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22) 
Alex Garcia added OpenTelemetry support to Datasette earlier this year. In today's Datasette Advent video he uses it to track down a slow SQL query in a dashboard built on 7 million flights, then fixes it with indexes. 
 The video features these plugins, all created by Alex: 
 
 datasette-otel-viewer for debugging traces locally 
 datasette-otel-otlp-exporter for sending them to OTLP endpoints 
 datasette-otel-file-exporter for exporting traces to JSON or Parquet, locally or in S3 
 
 

 Tags: youtube , datasette , alex-garcia , opentelemetry

</details>
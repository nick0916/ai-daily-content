---
id: inbox_b611d0ac
date: 2026-12-25
source_ref: "[[00-inbox/2026-12-25/1319-infoq-ai-ml-hardwood-1-1-evolves-the-ai-native-parqu-aa10]]"
title: "Hardwood 1.1 Evolves the AI-Native Parquet Reader into a Parallel Writer for Local and S3 Storage"
url: https://www.infoq.com/news/2026/12/java-parquet-writer/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering
source: infoq-ai-ml
published_at: 2026-12-25T06:06:00+00:00
fetched_at: 2026-12-29T13:45:47.514924+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Java 的 Parquet 函式庫 Hardwood 新增多執行緒寫入功能，不再只能讀。 **What** Hardwood 1.1 在原有 reader 之外加入寫入本機與 S3 的多執行緒 writer，並有更快的讀取與 ALP encoding 等新格式功能；自動化 benchmark 抓到過一次效能退化。升級需處理 breaking changes，ALP 與 ColumnWriter 仍屬實驗性。"
key_points:
  - "Hardwood 1.1 新增多執行緒寫入，支援本機與 S3"
  - "新增 ALP encoding 等格式功能，但 ALP 與 ColumnWriter 仍為實驗性"
  - "自動化 benchmark 曾抓到效能退化；升級需處理 breaking changes"
tags: [hardwood, parquet, jvm, s3, data-engineering]
topics: [engineering.architecture]
importance: 2
novelty: 2
insight_quality: 2
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## Hardwood 1.1 Evolves the AI-Native Parquet Reader into a Parallel Writer for Local and S3 Storage

Java 的 Parquet 函式庫 Hardwood 新增多執行緒寫入功能，不再只能讀。

**What** Hardwood 1.1 在原有 reader 之外加入寫入本機與 S3 的多執行緒 writer，並有更快的讀取與 ALP encoding 等新格式功能；自動化 benchmark 抓到過一次效能退化。升級需處理 breaking changes，ALP 與 ColumnWriter 仍屬實驗性。

### 重點
- Hardwood 1.1 新增多執行緒寫入，支援本機與 S3
- 新增 ALP encoding 等格式功能，但 ALP 與 ColumnWriter 仍為實驗性
- 自動化 benchmark 曾抓到效能退化；升級需處理 breaking changes

**原文：** [infoq-ai-ml](https://www.infoq.com/news/2026/12/java-parquet-writer/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Hardwood 1.1, a JVM library for Apache Parquet, adds multi-threaded writing to local storage and S3 alongside its existing reader. It includes faster reads, new format features such as ALP encoding, and automated benchmarks that caught a performance regression. Upgrading requires handling breaking changes, and ALP and ColumnWriter remain experimental. By Olimpiu Pop

</details>
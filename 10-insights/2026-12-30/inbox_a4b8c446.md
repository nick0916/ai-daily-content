---
id: inbox_a4b8c446
date: 2026-12-30
source_ref: "[[00-inbox/.../inbox_a4b8c446]]"
title: "Presentation: The Rise of the Streamhouse: Idea, Trade-Offs, and Evolution"
url: https://www.infoq.com/presentations/apache-fluss-streamhouse-streaming-lakehouse/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: infoq-main
published_at: 2026-12-30T11:00:00+00:00
fetched_at: 2026-12-31T00:32:13.415190+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "把資料流當成可查詢的資料表來存放，讓即時分析與 AI 工作負載共用同一份儲存。 **Why** 有狀態的 Flink 串流處理複雜，網路成本高，即時分析與湖倉常是分離的系統。 **How** 將串流建模為以 Apache Arrow、RocksDB 為底的可查詢資料表，並以零拷貝方式分層到湖倉，伺服器端做剪裁以降低網路成本。 **What** InfoQ 演講由 Giannis Polyzos 與 Anton Borisov 介紹開源串流儲存引擎 Apache Fluss 與 Streamhouse 架構，說明其取捨與演進。"
key_points:
  - "Apache Fluss：為 Streamhouse 架構設計的開源串流儲存引擎，把串流建模為可查詢的資料表"
  - "底層使用 Apache Arrow 與 RocksDB，並以零拷貝方式分層到 lakehouse"
  - "伺服器端剪裁（server-side pruning）降低網路成本，簡化有狀態的 Flink 處理，統一即時分析與 AI 工作負載"
tags: [apache-fluss, streamhouse, flink, lakehouse, streaming]
topics: [engineering.architecture]
importance: 2
novelty: 3
insight_quality: 3
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## Presentation: The Rise of the Streamhouse: Idea, Trade-Offs, and Evolution

把資料流當成可查詢的資料表來存放，讓即時分析與 AI 工作負載共用同一份儲存。

**Why** 有狀態的 Flink 串流處理複雜，網路成本高，即時分析與湖倉常是分離的系統。

**How** 將串流建模為以 Apache Arrow、RocksDB 為底的可查詢資料表，並以零拷貝方式分層到湖倉，伺服器端做剪裁以降低網路成本。

**What** InfoQ 演講由 Giannis Polyzos 與 Anton Borisov 介紹開源串流儲存引擎 Apache Fluss 與 Streamhouse 架構，說明其取捨與演進。

### 重點
- Apache Fluss：為 Streamhouse 架構設計的開源串流儲存引擎，把串流建模為可查詢的資料表
- 底層使用 Apache Arrow 與 RocksDB，並以零拷貝方式分層到 lakehouse
- 伺服器端剪裁（server-side pruning）降低網路成本，簡化有狀態的 Flink 處理，統一即時分析與 AI 工作負載

**原文：** [infoq-main](https://www.infoq.com/presentations/apache-fluss-streamhouse-streaming-lakehouse/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

# Presentation: The Rise of the Streamhouse: Idea, Trade-Offs, and Evolution

Giannis Polyzos and Anton Borisov explore Apache Fluss, an open-source streaming storage engine designed for the Streamhouse architecture. They explain how modeling streams as queryable tables backed by Apache Arrow, RocksDB, and zero-copy lakehouse tiering simplifies stateful Flink processing, cuts network costs via server-side pruning, and unifies real-time analytics and AI workloads. By Giannis Polyzos, Anton Borisov

</details>
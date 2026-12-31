---
id: inbox_924bde8e
date: 2026-12-30
source_ref: "[[00-inbox/.../inbox_924bde8e]]"
title: "Uber Migrates its Huge Data Lake to the Cloud Without Halting Production"
url: https://www.infoq.com/news/2026/12/uber-data-lake-migration/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: infoq-main
published_at: 2026-12-30T17:00:00+00:00
fetched_at: 2026-12-31T00:32:13.413241+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Uber 把 750 PB 的自建 Hadoop 資料湖搬上 Google Cloud，過程中生產環境不中斷。 **Why** 資料湖規模龐大且支撐線上營運，無法承受停機式的一次性遷移。 **How** 把資料湖營運成橫跨地端與雲端的混合環境，逐步搬遷。 **What** Uber 花三年完成 750 PB 地端 Hadoop 資料湖遷移到 Google Cloud Platform，期間生產作業維持不中斷。"
key_points:
  - "規模：750 PB 地端 Hadoop 資料湖，遷移至 Google Cloud Platform，歷時三年"
  - "成功關鍵：遷移期間讓資料湖以地端加雲端的混合環境運作"
  - "遷移全程生產作業未中斷"
tags: [uber, data-lake, cloud-migration, hadoop, gcp]
topics: [engineering.architecture]
importance: 2
novelty: 2
insight_quality: 3
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## Uber Migrates its Huge Data Lake to the Cloud Without Halting Production

Uber 把 750 PB 的自建 Hadoop 資料湖搬上 Google Cloud，過程中生產環境不中斷。

**Why** 資料湖規模龐大且支撐線上營運，無法承受停機式的一次性遷移。

**How** 把資料湖營運成橫跨地端與雲端的混合環境，逐步搬遷。

**What** Uber 花三年完成 750 PB 地端 Hadoop 資料湖遷移到 Google Cloud Platform，期間生產作業維持不中斷。

### 重點
- 規模：750 PB 地端 Hadoop 資料湖，遷移至 Google Cloud Platform，歷時三年
- 成功關鍵：遷移期間讓資料湖以地端加雲端的混合環境運作
- 遷移全程生產作業未中斷

**原文：** [infoq-main](https://www.infoq.com/news/2026/12/uber-data-lake-migration/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

# Uber Migrates its Huge Data Lake to the Cloud Without Halting Production

Uber completed a three-year migration of its 750 petabytes, on-premises Hadoop-based data lake to Google Cloud Platform, maintaining uninterrupted production operations throughout the process. A key factor in its success was operating the data lake as a hybrid environment spanning on-premises and cloud infrastructure. By Sergio De Simone

</details>
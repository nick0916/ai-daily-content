---
id: inbox_b3169ff1
date: 2026-12-14
source_ref: "[[00-inbox/2026-12-14/0330-uber-engineering-how-uber-migrated-1-5-million-cores-and-5927]]"
title: "How Uber Migrated 1.5 Million cores and 750 Petabytes of Datalake to the Cloud"
url: https://www.uber.com/us/en/blog/uber-data-lake/
source: uber-engineering
published_at: 2026-12-14T00:00:00+00:00
fetched_at: 2027-01-02T03:34:06.116075+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Uber 花三年把整個批次資料湖從自建機房搬上 Google Cloud，搬遷期間線上工作照跑，而使用者幾乎感覺不到。 **Why** 機房要按 zone 依期限退役，雲端預算固定、地端與雲端之間頻寬有限，且不能中斷生產；搬遷單位是運算資源池，但資料依血緣相依，搬一個池會讓生產者與消費者分散在兩個環境。 **How** 用兩個聯邦式 Hive Metastore 形成跨環境單一命名空間，每個資料集只有一個可寫的 primary，並依讀取與變更量逐資料集決定使用複本或遠端讀取，由 HiveSync 非同步增量同步；排程式 ETL 因不能讀到落後的複本而需搭配新鮮度排程，遷移順序也不依相依圖而是依資源池與團隊邊界切割。 **What** Uber 將 750 PB 資料與 150 萬核運算，從地端 Hadoop 搬到 GCP；2026 年 11 月最後的地端 zone 退役，遷移達 100%，共跨 7 個地端 zone。複本占比從 2023 年 Q2 不到 10% 升到 2025 年初高峰 54%，之後僅雲端資料於 2025 年 Q2 約 70%、2026 年 Q2 超過 85%，2026 年 Q4 全數上雲；這是系列第一篇，後段談的 HDFS 與 GCS 儲存抽象因內容被截斷，無法在此詳述。"
key_points:
  - "規模：750 PB 資料、150 萬核運算、7 個地端 zone；2026 年 11 月遷移 100% 完成"
  - "資料放置三態：僅地端、複製、僅雲端；複本占比 2023 Q2 不到 10%，2025 年初高峰 54%，僅雲端資料 2025 Q2 約 70%、2026 Q2 超過 85%"
  - "核心規則：每個資料集同一時間只有一個環境可寫（primary），其他環境不論有無複本皆禁寫；複製為非同步最終一致並有對帳服務，排程式 ETL 需靠新鮮度排程避免讀到落後資料，臨時查詢可容忍有界過期"
tags: [data-lake, cloud-migration, hybrid-cloud, hadoop, gcp, uber]
topics: [engineering.architecture, product_and_org.adoption]
importance: 3
novelty: 3
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## How Uber Migrated 1.5 Million cores and 750 Petabytes of Datalake to the Cloud

Uber 花三年把整個批次資料湖從自建機房搬上 Google Cloud，搬遷期間線上工作照跑，而使用者幾乎感覺不到。

**Why** 機房要按 zone 依期限退役，雲端預算固定、地端與雲端之間頻寬有限，且不能中斷生產；搬遷單位是運算資源池，但資料依血緣相依，搬一個池會讓生產者與消費者分散在兩個環境。

**How** 用兩個聯邦式 Hive Metastore 形成跨環境單一命名空間，每個資料集只有一個可寫的 primary，並依讀取與變更量逐資料集決定使用複本或遠端讀取，由 HiveSync 非同步增量同步；排程式 ETL 因不能讀到落後的複本而需搭配新鮮度排程，遷移順序也不依相依圖而是依資源池與團隊邊界切割。

**What** Uber 將 750 PB 資料與 150 萬核運算，從地端 Hadoop 搬到 GCP；2026 年 11 月最後的地端 zone 退役，遷移達 100%，共跨 7 個地端 zone。複本占比從 2023 年 Q2 不到 10% 升到 2025 年初高峰 54%，之後僅雲端資料於 2025 年 Q2 約 70%、2026 年 Q2 超過 85%，2026 年 Q4 全數上雲；這是系列第一篇，後段談的 HDFS 與 GCS 儲存抽象因內容被截斷，無法在此詳述。

### 重點
- 規模：750 PB 資料、150 萬核運算、7 個地端 zone；2026 年 11 月遷移 100% 完成
- 資料放置三態：僅地端、複製、僅雲端；複本占比 2023 Q2 不到 10%，2025 年初高峰 54%，僅雲端資料 2025 Q2 約 70%、2026 Q2 超過 85%
- 核心規則：每個資料集同一時間只有一個環境可寫（primary），其他環境不論有無複本皆禁寫；複製為非同步最終一致並有對帳服務，排程式 ETL 需靠新鮮度排程避免讀到落後資料，臨時查詢可容忍有界過期

**原文：** [uber-engineering](https://www.uber.com/us/en/blog/uber-data-lake/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

How Uber Migrated 1.5 Million cores and 750 Petabytes of Datalake to the Cloud

Introduction

Conclusion

Migration Context

Hybrid Data Lake: Architecture

Selective Replication

Making GCS Transparent to Existing Workloads

Moving Workloads: Planning and Migrating in Batches

Acknowledgments

Principal Engineer

Senior Director of Engineering

Principal Engineer

Over the past three years, Uber migrated its entire batch data lake, 750 PB of data and 1.5 million cores of compute, from on-prem Apache Hadoop® infrastructure to GCP (Google Cloud Platform TM ). In November 2026, with the decommissioning of the last on-prem zones serving the data lake, the migration reached 100%. The data platform powers mission-critical workloads across the business, from near-real-time operational pipelines to large-scale analytical jobs, and operates across varying freshness and consistency requirements depending on the workload. The migration ran zone by zone across 7 on-prem zones, under a fixed cloud budget and a constrained network link, while production workloads kept running.

Earlier blogs in this series covered how we structured GCP's resource hierarchy, how projects were organized, how buckets were allocated, and how on-prem KerberosTM credentials are exchanged for scoped GCP access tokens through the SAS (Storage Access Service). This blog covers how we actually got there: the engineering required to run a hybrid data lake at scale, where data was spread across on-prem and cloud and workloads had to find and consume it reliably.

This blog is the first in a series. It introduces the architecture, the consistency mechanisms, and the storage abstractions that made it work.

Uber’s batch data stack migrated to GCP from on-prem zones as a multi-year program. We refer to this program as Cloudlake migration, and to the hybrid data platform that ran during it as Cloudlake. Compute moved to cloud zones and storage moved from HDFSTM to GCS, and the goal was to make that move invisible to the platform’s users. Yearly migration targets had to be met within these constraints.

Constraint

Description

How we met it

On-prem zone decommission alignment

Every workload and dataset in a zone had to move before that zone's decommission date

Zone level migration planning, with compute resource pools as the unit of planning

Cloud capacity budget

On-prem and cloud could run in parallel only within an approved budget, so over-provisioning was not an option

Selective replication, and planning that minimized data and pools duplicated across environments

Network capacity

Bandwidth between on-prem and cloud was limited

Per dataset replication decisions, bandwidth caps in planning, and auto-moving the most I/O heavy pipelines to the cloud

No impact to production with zero downtime

Workloads stayed available and correct, with only bounded data delay

One namespace across both environments, a single write primary per dataset, the Routability Service, freshness-based scheduling, storage abstractions, and batch hand-overs with rollback

Table 1: Constraints to batch data stack migration.

Each zone decommission reclaimed all of the zone’s physical resources. The unit of migration was a compute resource pool (an Apache YARNTM queue or Kubernetes® cluster), the granularity at which capacity, quota, and ownership are assigned. Pools map to teams, but data follows lineage, the dependency graph of which pipelines produce and consume each dataset. Moving a pool split producers and consumers across environments, and widely-consumed datasets had consumers in nearly every pool.

The result was two coexisting data lakes, on-premises and cloud, each authoritative for part of the namespace. Cloud datasets weren't just replication targets; workloads natively produced new data there. Throughout the migration, dependencies crossed the boundary in both directions: on-premises jobs read cloud datasets, and cloud jobs read on-premises datasets.

Each such dependency could be served remotely, consuming cross-provider bandwidth on every read, or from a local replica, consuming bandwidth on every change, at the cost of duplicate storage and of keeping the copies consistent. Remote here means across providers, not regions, since the on-prem and cloud zones sat in the same geographic region. The tradeoff came down to bytes read across the boundary against bytes changed. A dataset read by hundreds of pipelines and rarely changed justified a replica. A large dataset rewritten every hour but read only a few times a day was cheaper to read remotely.

Cloudlake made that choice per dataset and hid the outcome from the workload behind a single logical namespace: Apache SparkTM and Presto® queried tables by name, and a table’s data could reside on-prem, in GCP, or both without the query changing. Two properties made this hold: a namespace spanning both environments, so a table written in one was resolvable and readable from the other, and a policy that decided, per dataset, whether a second copy was justified.

Two federated HMS (Apache HiveTM Metastores), one on-prem and one in the cloud, managed table metadata across the unified namespace. When a workload needed a dataset that resided in the other environment, HMS federation resolved its location transparently, without exposing the physical placement to the job. Data replication across environments was managed by HiveSync , which incrementally synced datasets across the on-prem/cloud boundary. Replication was asynchronous and eventually converged, with a reconciliation service catching missed changes. Figure 2 shows three example tables.

Full replicas everywhere were never an option, because on-prem capacity shrank with every zone decommissioned. The choice between a local copy and a remote read was made per dataset based on its access pattern. The decision also weighed available network capacity against storage cost and the consistency overhead that replication introduces. How access patterns are observed and measured at Uber’s scale is covered in our I/O observability blog . For the later zones, these decisions came from an offline optimization model built on the ideas in Moirai: Optimizing Placement of Data and Compute in Hybrid Clouds , described below.

This selective approach produced three data placement patterns:

Replicated (like T_1 in Figure 2), where the dataset existed in both environments. One copy was the primary (actively written to); the other was the secondary (incrementally replicated). Workloads in either environment could read from the local copy, subject to freshness constraints.

Cloud only (like T_3 in Figure 2), where the dataset existed only in GCS. This was the end state. As HDFS capacity was wound down and on-prem copies were removed, this category grew with every zone decommissioned until cloud held every dataset. On-prem workloads that needed these datasets read them cross-environment through federated HMS resolution.

On-prem only (like T_2 in Figure 2), where the dataset existed only on-prem and hadn’t yet been migrated. Cloud workloads that needed it read it cross-environment through federated HMS resolution, until it was migrated or replicated. This category shrank to zero as the last zones were decommissioned.

The distribution shifted every quarter as on-prem zones were decommissioned. Replicated data grew from under 10% in Q2 2023 to nearly half by Q2 2024, peaking at 54% in early 2025. Cloud only data then took over, reaching about 70% by Q2 2025 and over 85% by Q2 2026. By Q4 2026, the entire data lake was in the cloud.

For every dataset, exactly one environment held write authority: the primary. No other environment could write to it, whether that environment held a secondary, incrementally synced copy or no copy at all. This was a correctness requirement. Writes landing anywhere other than the primary would have created concurrent updates that can’t be cleanly reconciled at scale, so writes were allowed only on each dataset’s primary side and blocked everywhere else, copy or no copy. The consistency mechanisms described below were built on this rule.

The conventional mental model for migrating a data platform is to follow the dependency graph of workloads and datasets–either bottom-up, starting with leaf consumers and working back to source tables, or top-down, migrating source datasets first and letting downstream workloads follow. Both approaches are intuitive because data crosses between on-prem and cloud in only one direction. In a bottom-up migration, consumers already in the cloud read their inputs from on-prem. In a top-down migration, consumers still on-prem read the outputs of producers already in the cloud.

We didn’t follow this model. Cloudlake migration moved in a non-linear order, cutting across the dependency graph rather than traversing it, because of how compute capacity is organized and released.

As noted above, the unit of migration was a compute resource pool. Each on-prem zone hosted compute resource pools that had to be fully evacuated before the zone could be decommissioned. If migration had followed the dependency graph, there would have been no guarantee that a given pool's workloads would all migrate together, because a pool's workloads are spread across many parts of the dependency graph. Maintaining dependency-graph ordering during migration would have left pools partially evacuated indefinitely. A partially evacuated pool cannot be decommissioned. Pools are sized for peak load, and batch workloads peak at different times of day, so moving half of a pool's workloads does not free half of its capacity. Shrinking the pool early risks capacity failures for the workloads left behind.

Beyond compute resource pool boundaries, migration also followed team and business-unit boundaries. Teams migrated their workloads and datasets together, regardless of where the datasets were in the broader dependency graph. This was operationally pragmatic but further decoupled migration order from data lineage order.

The consequence of all this was that at any point during the migration, a workload could depend on datasets in different environments—some on-prem, some in cloud, some replicated across both. The dependency graph was split across environments in arbitrary ways, and this was expected and by design.

Replication was asynchronous and incremental, so the system didn’t offer read-after-write semantics across environments. A workload reading a secondary copy could observe a state behind the primary. The consistency model was therefore workload-differentiated. Ad hoc and interactive reads tolerated bounded staleness and could be served from whichever environment held a copy within acceptable freshness bounds. Scheduled ETL pipelines couldn’t. A pipeline’s output becomes the input of the pipelines downstream of it, so running against a lagging replica propagates the error through the graph.

Three mechanisms implemented this. The first two governed reads and differed by whether a local copy existed. The third governed when scheduled pipelines were allowed to start.

Together, these mechanisms let production keep running through the migration. No query had to be rewritten, no pipeline read data that was behind its upstream without first being held back, and the only visible cost was a short delay on some runs. What remained was making the storage layer itself invisible to workloads, now that the data sat on GCS rather than HDFS.

The consistency mechanisms above assumed that once a workload was routed to the right data, it could read or write it without issue. In practice, this assumption required significant engineering to hold true.

HDFS and GCS have meaningfully different object models, write semantics, and path conventions. Thousands of existing pipelines and tools were built against HDFS assumptions and hardcodings accumulated over years. Simply pointing them at GCS would have broken many of them in subtle ways. R

[... truncated for safety ...]

</details>
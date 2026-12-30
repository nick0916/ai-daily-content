---
id: inbox_c82d05fe
date: 2026-12-18
source_ref: "[[00-inbox/2026-12-18/1318-latent-space-the-battle-for-the-context-layer-why-dat-241a]]"
title: "The Battle for the Context Layer: Why Databricks Open-Sourced Unity Ontology"
url: https://latent.space/p/databricks-unity-ontology/
source: latent-space
published_at: 2026-12-18T17:59:00+00:00
fetched_at: 2026-12-29T13:34:35.387884+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Databricks 把企業 AI 用的「上下文層」開源，讓任何 agent 都能接上同一份企業知識。 **Why** Databricks CTO 認為上下文層已是企業 AI 的瓶頸；模型愈來愈可互換，企業會想自己掌握並替換的就是上下文層。 **How** Unity Ontology 像自我更新的知識庫，用類似 PageRank 的 OntoRank 依被引用與使用程度排序資訊，並納入組織階層來判斷權威性；任何 agent 可透過 MCP 連入。 **What** Databricks 宣布開源 Unity Ontology（原 Genie Ontology），初版在 Unity Catalog OSS 的分支，含 Ontology Manager、MCP 與 API，並計畫支援 RDF、OWL 等格式匯入匯出。公司同時宣布 40 億美元策略融資、估值 2,360 億美元、營收年化超過 80 億美元（年增逾 70%）；競品包括 Snowflake、Palantir、Microsoft、NVIDIA（僅 NVIDIA 同樣開源）。"
key_points:
  - "Unity Ontology 開源初版位於 Unity Catalog OSS 分支，附 Ontology Manager、MCP 與 API，規劃支援 RDF、OWL、OKF、Apache Ossie"
  - "OntoRank 類比 PageRank：依引用與使用量排序，並加入組織階層，故資料權威性也取決於來源者在組織中的職位"
  - "任何 agent 都能透過 MCP 連接，因此更名為 Unity；Databricks 主張 Genie 在遵守治理與權限政策下推理企業資料更強，策略上是即使輸掉 agent 之爭，仍可成為組織的 AI 資料樞紐"
tags: [databricks, unity-ontology, context-layer, mcp, enterprise-agents]
topics: [agents.mcp, engineering.architecture, product_and_org.product]
importance: 3
novelty: 3
insight_quality: 3
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## The Battle for the Context Layer: Why Databricks Open-Sourced Unity Ontology

Databricks 把企業 AI 用的「上下文層」開源，讓任何 agent 都能接上同一份企業知識。

**Why** Databricks CTO 認為上下文層已是企業 AI 的瓶頸；模型愈來愈可互換，企業會想自己掌握並替換的就是上下文層。

**How** Unity Ontology 像自我更新的知識庫，用類似 PageRank 的 OntoRank 依被引用與使用程度排序資訊，並納入組織階層來判斷權威性；任何 agent 可透過 MCP 連入。

**What** Databricks 宣布開源 Unity Ontology（原 Genie Ontology），初版在 Unity Catalog OSS 的分支，含 Ontology Manager、MCP 與 API，並計畫支援 RDF、OWL 等格式匯入匯出。公司同時宣布 40 億美元策略融資、估值 2,360 億美元、營收年化超過 80 億美元（年增逾 70%）；競品包括 Snowflake、Palantir、Microsoft、NVIDIA（僅 NVIDIA 同樣開源）。

### 重點
- Unity Ontology 開源初版位於 Unity Catalog OSS 分支，附 Ontology Manager、MCP 與 API，規劃支援 RDF、OWL、OKF、Apache Ossie
- OntoRank 類比 PageRank：依引用與使用量排序，並加入組織階層，故資料權威性也取決於來源者在組織中的職位
- 任何 agent 都能透過 MCP 連接，因此更名為 Unity；Databricks 主張 Genie 在遵守治理與權限政策下推理企業資料更強，策略上是即使輸掉 agent 之爭，仍可成為組織的 AI 資料樞紐

**原文：** [latent-space](https://latent.space/p/databricks-unity-ontology/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

This week Databricks announced the open-sourcing of Unity Ontology, a context layer for data that was previously known as Genie Ontology. This follows on from last month’s release of a new version of Genie , the company’s “always-on, autonomous agent for enterprise work.” Databricks also announced $4 billion in strategic funding at a $236B valuation . For a company that initially began in the big data era of the 2010s, it has been growing remarkably well in the AI era — it’s surpassed an $8 billion revenue run-rate , an increase of more than 70% year-over-year. Crucially, Databricks says the latest funding will be used to advance Genie and Unity Ontology , an indication that Databricks is going all-in on enterprise agents. This is no longer just a data lakes company! Unity Ontology architecture; diagram by Databricks To understand how Genie and Unity Ontology work together, we spoke with Genie product lead, Ken Wong . Using Genie and Unity Ontology When Wong starts every work day, he does a “vibe check” with his agent. Because Genie is connected to Databricks’ product usage data and Slack, it will correlate business data with Slack conversations — across both internal channels and external discussions with customers. “Over the last...let’s call it three months, [Genie] has developed this understanding of how these conversations map to individuals and topics that I care about,” he explained. “And it'll actually draft up emails and Slacks for me to go ping different groups inside the organization about these different hot topics.” He joked that Genie is more articulate than him, but more importantly “has a much more complete view of the business than I do.” That wider view is courtesy of Unity Ontology. The Databricks “Data + AI Platform”; diagram via Databricks website Databricks describes Unity Ontology as “an open, governed context layer that every business can own.” On the open sourcing, Databricks stated that an initial implementation of Unity Ontology has been released “on a branch in Unity Catalog OSS ,” the company’s existing governance platform. The two products together “bring data, AI, and enterprise context under one open governance model.” Also part of the overall package is Ontology Manager (the control plane), the Unity Ontology MCP , and various APIs . Databricks plans to support ontology import and export in formats including RDF, OWL, OKF and Apache Ossie. The context layer market Back in June, we had Databricks cofounders Matei Zaharia and Reynold Xin on the podcast to discuss how the company is moving beyond the lakehouse into a full data-and-AI operating system . That was shortly after Genie Ontology was launched , alongside Genie One, which expanded the original Genie beyond conversational analytics. Since that time, Databricks has become more focused on the context layer . After noting customer feedback on the initial releases in June, Databricks clearly saw an opportunity for its software to be a central hub for AI data and agents. Per CEO Ali Ghodsi’s tweet this week , that eventually led to the decision to open source the ontology. When announcing Unity Ontology, CTO Zaharia wrote that “context layers are increasingly the bottleneck for enterprise AI and are so important that we believe they will need to be open and easily extendable by every company.” The fact that Databricks is open-sourcing its context layer is a hint that this is already a competitive market. Snowflake, Palantir, Microsoft and NVIDIA offer the closest comparisons to Databricks’ Unity Ontology. Of these, only NVIDIA has also open-sourced its product. But as the table below shows, the context layer market is broader. Atlassian’s Teamwork Graph , for example, focuses on connecting work across apps. This market will continue to heat up as the AI era matures. That’s because as frontier AI models become more and more interchangeable , it’s not just the harness layer that businesses will want to swap out or customize. It’ll be the context layer, too. Especially since managing your business data will be a key differentiator in enterprise AI. The Unity Ontology approach to context layers Of all Databricks’ competitors, the one most associated with ontologies is Palantir . Fundamentally, Palantir aims to build a “ digital twin ” of how a business operates. Whereas Databricks’ Unity Ontology is more like a self-updating knowledge base , which both Genie and external agents can use. View post on X ↗ How Unity Ontology gathers and manages contextual data has similarities to Google’s search engine. Like Google with its PageRank algorithm, Unity Ontology automatically learns organizational knowledge and ranks its authority . Rather unimaginatively, Databricks named its system OntoRank . Just like its namesake, OntoRank ranks pieces of information based in part on how much they’re referenced and used. There are differences. When ranking a piece of data, OntoRank takes into account its organizational context . “So we support, natively, concepts like an organizational hierarchy ,” said Wong, “so that we know not only is this person authoritative because they're heavily referenced, [but that] any knowledge derived from their works is authoritative by virtue of their position in the organization.” Unity Catalog; via Databricks GitHub Team members can also manually curate certain types of knowledge — such as “domains” and “pages.” Why use Genie instead of another agent? Wong described Genie plus the context layer as “sort of giving me tentacles into the business that I otherwise wouldn't have.” But the agent part doesn’t have to be Genie. Any agent can connect to Unity Ontology via MCP. That’s part of the reason why Databricks changed the name from Genie Ontology to Unity Ontology, because it “now goes beyond Genie to power agents from any vendor.” Diagram via Databricks That said, Databricks would obviously prefer you to use Genie. According to Wong, other agents aren’t as good at reasoning about enterprise data. “The current agents that are out there just aren't very good at some of the tasks,” he said. In Wong’s view, the key to agents' reasoning on business data is “understanding the translation between what the user is saying and how that maps to [how] the data is packaged and represented inside the system.” There can also be issues with connecting to data systems inside an organization — authorization, permissions, and so on. Wong claimed that Genie, on the other hand, reasons about an organization’s data “by leveraging context and respecting all the governance and data policies that you have in place.” View post on X ↗ So the battle for the context layer in the enterprise is about more than ontologies. It’s also about how agents can reason with that context. That makes open-sourcing its context layer even more strategically smart for Databricks. It may never win the agents battle inside a particular organization (especially competing against the likes of Anthropic and OpenAI). But if Unity Ontology is the context layer, then Databricks becomes the AI data hub for that organization.

</details>
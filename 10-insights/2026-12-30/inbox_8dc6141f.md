---
id: inbox_8dc6141f
date: 2026-12-30
source_ref: "[[00-inbox/.../inbox_8dc6141f]]"
title: "Parcel 3 Alpha: Full Rust Rewrite, Native Plugins, and 100x Cold Build Speedup"
url: https://www.infoq.com/news/2026/12/parcel-3-alpha-rust/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: infoq-main
published_at: 2026-12-30T07:52:00+00:00
fetched_at: 2026-12-31T00:32:13.416728+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "前端打包工具 Parcel 改用 Rust 全部重寫，不再依賴 Node.js。 **Why** 原本的 Parcel 2 在冷啟動建置速度與記憶體使用上有改進空間。 **How** 以 Rust 寫成單一原生執行檔，支援原生外掛，並內建 QuickJS 執行環境來跑 JavaScript 外掛。 **What** Parcel 3 alpha 於 2026 年 11 月釋出，官方稱冷啟動建置大幅加快（標題為 100x）、記憶體更低；但 scope hoisting 與部分功能被移除或尚缺，12 月的基準測試結果好壞參半。"
key_points:
  - "Parcel 3 alpha（2026 年 11 月）以 Rust 重寫為單一原生執行檔，不需要 Node.js"
  - "支援原生外掛，並以 QuickJS 執行 JavaScript 外掛"
  - "scope hoisting 與部分功能被移除或缺少；12 月基準測試結果好壞參半，標題的 100x 冷啟動加速為專案自述"
tags: [parcel, rust, bundler, build-tools, quickjs]
topics: [engineering.architecture]
importance: 2
novelty: 3
insight_quality: 2
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## Parcel 3 Alpha: Full Rust Rewrite, Native Plugins, and 100x Cold Build Speedup

前端打包工具 Parcel 改用 Rust 全部重寫，不再依賴 Node.js。

**Why** 原本的 Parcel 2 在冷啟動建置速度與記憶體使用上有改進空間。

**How** 以 Rust 寫成單一原生執行檔，支援原生外掛，並內建 QuickJS 執行環境來跑 JavaScript 外掛。

**What** Parcel 3 alpha 於 2026 年 11 月釋出，官方稱冷啟動建置大幅加快（標題為 100x）、記憶體更低；但 scope hoisting 與部分功能被移除或尚缺，12 月的基準測試結果好壞參半。

### 重點
- Parcel 3 alpha（2026 年 11 月）以 Rust 重寫為單一原生執行檔，不需要 Node.js
- 支援原生外掛，並以 QuickJS 執行 JavaScript 外掛
- scope hoisting 與部分功能被移除或缺少；12 月基準測試結果好壞參半，標題的 100x 冷啟動加速為專案自述

**原文：** [infoq-main](https://www.infoq.com/news/2026/12/parcel-3-alpha-rust/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

# Parcel 3 Alpha: Full Rust Rewrite, Native Plugins, and 100x Cold Build Speedup

Parcel 3 alpha, released in November 2026, rewrites the bundler in Rust as a single native binary without Node.js. The project reports much faster cold builds and lower memory use than Parcel 2. It supports native plugins and a QuickJS runtime for JavaScript plugins. Scope hoisting and some features are removed or missing. A December benchmark showed mixed results. By Daniel Curtis

</details>
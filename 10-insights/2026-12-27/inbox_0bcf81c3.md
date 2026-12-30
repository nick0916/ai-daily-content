---
id: inbox_0bcf81c3
date: 2026-12-27
source_ref: "[[00-inbox/2026-12-27/1319-lobsters-ai-shardstow-offline-neural-ebook-vault-in-d187]]"
title: "ShardStow: offline neural ebook vault in Rust (integer-only, no mmap)"
url: https://softwaremechanic.mataroa.blog/blog/neural-compression-for-quick-moving-a-bunch-of-e-books-from-computer-to-an-android-app/
source: lobsters-ai
published_at: 2026-12-27T08:37:41-06:00
fetched_at: 2026-12-29T14:06:18.950993+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用純整數運算的神經壓縮，把電子書打包成可離線讀取的 USB 檔案庫。 **Why** 作者因 Anna's Archive 下線，想要一個能離線攜帶、快速解壓的電子書工具。 **How** 以神經文字壓縮為核心，讀取端限定純整數運算（不用 f32/f64）、不使用 mmap、僅用 CPU 解碼（AVX2/VNNI、NEON/SDOT，另有 scalar fallback），USB 上也不放 inverted index 或向量資料庫。 **What** 專案為 ShardStow v0.0.15，原始碼公開於 github.com/nandhinianandj/shardstow；完整數據位於 encoder/MODEL_RESULTS.md，但貼文本身未列出數字。"
key_points:
  - "v0.0.15；讀取端限純整數、無 mmap、僅 CPU 解碼，支援 AVX2/VNNI、NEON/SDOT 與 scalar fallback"
  - "USB 上不放全文 inverted index 或向量資料庫"
  - "貼文後半為 Gemini 生成並經作者編修，作者自述尚未深入細節"
tags: [neural-compression, rust, offline-reader, ebook, integer-inference]
topics: [engineering.inference]
importance: 2
novelty: 3
insight_quality: 2
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## ShardStow: offline neural ebook vault in Rust (integer-only, no mmap)

用純整數運算的神經壓縮，把電子書打包成可離線讀取的 USB 檔案庫。

**Why** 作者因 Anna's Archive 下線，想要一個能離線攜帶、快速解壓的電子書工具。

**How** 以神經文字壓縮為核心，讀取端限定純整數運算（不用 f32/f64）、不使用 mmap、僅用 CPU 解碼（AVX2/VNNI、NEON/SDOT，另有 scalar fallback），USB 上也不放 inverted index 或向量資料庫。

**What** 專案為 ShardStow v0.0.15，原始碼公開於 github.com/nandhinianandj/shardstow；完整數據位於 encoder/MODEL_RESULTS.md，但貼文本身未列出數字。

### 重點
- v0.0.15；讀取端限純整數、無 mmap、僅 CPU 解碼，支援 AVX2/VNNI、NEON/SDOT 與 scalar fallback
- USB 上不放全文 inverted index 或向量資料庫
- 貼文後半為 Gemini 生成並經作者編修，作者自述尚未深入細節

**原文：** [lobsters-ai](https://softwaremechanic.mataroa.blog/blog/neural-compression-for-quick-moving-a-bunch-of-e-books-from-computer-to-an-android-app/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

With Anna's Archive going down, I was enraged at the nature of the publishing houses, IP monopolies and their violence(not direct, but indirect I still remember Aaron Swartz) once again. Only this time even though I still hadn't had bandwidth for developing something, I had Gen. AI and a google gemini access. So did some research, readings and decided to build a compaction tool for e-books that can be plugged in via USB drive to a mobile and read offline. (It needed to be fast, compact compression and fast extraction too.... ) .. So here's the result...
Rest of the text below is gemini generated and me edited..I'm yet to dive into the details... I hope to find time to do that and blog here https://softwaremechanic.mataroa.blog/ 
 #Gen.AI text below: 
 I built ShardStow (v0.0.15) to see how far neural text compression can go under strict reader constraints: pure integer math (no f32/f64 in the reader crates), no mmap, CPU-only decode (AVX2/VNNI, NEON/SDOT, scalar fallback), and no body inverted index or vector DB on the USB drive. 
 Full tables and raw telemetry are in encoder/MODEL_RESULTS.md and encoder/models_registry.json.
The github repo is at https://github.com/nandhinianandj/shardstow 
 Comments

</details>
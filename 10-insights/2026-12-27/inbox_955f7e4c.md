---
id: inbox_955f7e4c
date: 2026-12-27
source_ref: "[[00-inbox/2026-12-27/1319-infoq-main-bend-2-a-new-fast-language-for-llms-with-9cb2]]"
title: "Bend 2: a New Fast Language for LLMs with Lean-Like Proofs That Compiles Seamlessly to CPUs and GPUs"
url: https://www.infoq.com/news/2026/12/bend-formal-autoresearch-loops/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: infoq-main
published_at: 2026-12-27T11:18:00+00:00
fetched_at: 2026-12-29T13:45:26.560473+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "一種寫起來像 Python、卻能自動平行化並直接編譯到 CPU 或 GPU 的新語言。 **What** 函數式程式設計研究者 Victor Taelin 在 SF Lean Meetup 介紹 Bend 2，語法類似 Python，可自動平行化並直接編譯成原生機器碼或 GPU kernel，程式碼中不需處理 thread、lock、mutex、CUDA 或 Metal。原文摘要未提供效能數據。"
key_points:
  - "Bend 2 為類 Python 語法的語言，具自動平行化"
  - "可直接編譯為原生機器碼或 GPU kernel"
  - "程式碼中不需 thread、lock、mutex、CUDA、Metal 等抽象"
tags: [bend, programming-language, gpu, parallelism, lean]
topics: [engineering.architecture, engineering.inference]
importance: 2
novelty: 3
insight_quality: 2
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## Bend 2: a New Fast Language for LLMs with Lean-Like Proofs That Compiles Seamlessly to CPUs and GPUs

一種寫起來像 Python、卻能自動平行化並直接編譯到 CPU 或 GPU 的新語言。

**What** 函數式程式設計研究者 Victor Taelin 在 SF Lean Meetup 介紹 Bend 2，語法類似 Python，可自動平行化並直接編譯成原生機器碼或 GPU kernel，程式碼中不需處理 thread、lock、mutex、CUDA 或 Metal。原文摘要未提供效能數據。

### 重點
- Bend 2 為類 Python 語法的語言，具自動平行化
- 可直接編譯為原生機器碼或 GPU kernel
- 程式碼中不需 thread、lock、mutex、CUDA、Metal 等抽象

**原文：** [infoq-main](https://www.infoq.com/news/2026/12/bend-formal-autoresearch-loops/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Victor Taelin, a functional programming researcher, presented Bend 2 at the SF Lean Meetup. Bend 2 is a Python-like language with automatic parallelism that compiles straight to native machine code or GPU kernels with minimal engineering effort, e.g., no threads, locks, mutexes, CUDA, Metal abstractions in the code. By Bruno Couriol

</details>
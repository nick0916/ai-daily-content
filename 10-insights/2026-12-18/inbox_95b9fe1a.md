---
id: inbox_95b9fe1a
date: 2026-12-18
source_ref: "[[00-inbox/2026-12-18/1318-simon-willison-ijson-pyodide-3-6-0-post1-847f]]"
title: "ijson-pyodide 3.6.0.post1"
url: https://simonwillison.net/2026/Dec/18/ijson-pyodide/
source: simon-willison
published_at: 2026-12-18T17:30:39+00:00
fetched_at: 2026-12-29T13:32:41.180574+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "替缺少 WebAssembly 版本的 Python 套件 ijson 補上 Pyodide wheel，讓它能在瀏覽器裡跑。 **Why** ijson 在 PyPI 上還沒有 WebAssembly/Pyodide wheel，而 Datasette 外掛現在能在 Datasette Lite 運作，作者因此不斷遇到需要 Pyodide wheel 的依賴。 **How** 另外發布 ijson-pyodide 作為過渡方案，並在 pyproject.toml 用平台標記依賴：非 emscripten 用 ijson，emscripten 用 ijson-pyodide。 **What** ijson-pyodide 3.6.0.post1 發布，為 ijson 串流 JSON 解析器的 stop-gap，等官方提供自己的 wheel 為止；先前也做過類似的 re2-pyodide。"
key_points:
  - "ijson-pyodide 3.6.0.post1 作為 ijson 官方 Pyodide wheel 出現前的過渡套件"
  - "pyproject.toml 用 sys_platform 標記：`ijson; sys_platform != 'emscripten'` 與 `ijson-pyodide; sys_platform == 'emscripten'`"
  - "Datasette 外掛可在 Datasette Lite 運作後，作者持續遇到需要 Pyodide wheel 的依賴，先前已做 re2-pyodide"
tags: [pyodide, webassembly, python, datasette-lite, ijson]
topics: [engineering.architecture]
importance: 1
novelty: 2
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## ijson-pyodide 3.6.0.post1

替缺少 WebAssembly 版本的 Python 套件 ijson 補上 Pyodide wheel，讓它能在瀏覽器裡跑。

**Why** ijson 在 PyPI 上還沒有 WebAssembly/Pyodide wheel，而 Datasette 外掛現在能在 Datasette Lite 運作，作者因此不斷遇到需要 Pyodide wheel 的依賴。

**How** 另外發布 ijson-pyodide 作為過渡方案，並在 pyproject.toml 用平台標記依賴：非 emscripten 用 ijson，emscripten 用 ijson-pyodide。

**What** ijson-pyodide 3.6.0.post1 發布，為 ijson 串流 JSON 解析器的 stop-gap，等官方提供自己的 wheel 為止；先前也做過類似的 re2-pyodide。

### 重點
- ijson-pyodide 3.6.0.post1 作為 ijson 官方 Pyodide wheel 出現前的過渡套件
- pyproject.toml 用 sys_platform 標記：`ijson; sys_platform != 'emscripten'` 與 `ijson-pyodide; sys_platform == 'emscripten'`
- Datasette 外掛可在 Datasette Lite 運作後，作者持續遇到需要 Pyodide wheel 的依賴，先前已做 re2-pyodide

**原文：** [simon-willison](https://simonwillison.net/2026/Dec/18/ijson-pyodide/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Release: ijson-pyodide 3.6.0.post1 
 See alse re2-pyodide the other day - the ijson Python streaming JSON parser library doesn't yet have a WebAssembly/Pyodide wheel on PyPI, so I've published this one as a stop-gap until they have their own. 
 You can use it in pyproject.toml like this: 
 dependencies = [
 "ijson; sys_platform != 'emscripten'",
 "ijson-pyodide; sys_platform == 'emscripten'",
]
 
 Now that Datasette plugins work in Datasette Lite I keep finding dependencies like this that need a Pyodide wheel. 
 
 
 Tags: pyodide , webassembly , python , projects , json , datasette-lite

</details>
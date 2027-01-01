---
id: inbox_e3e78b72
date: 2026-12-31
source_ref: "[[00-inbox/2026-12-31/0646-simon-willison-unkernel-d076]]"
title: "unkernel"
url: https://simonwillison.net/2026/Dec/31/unkernel/
source: simon-willison
published_at: 2026-12-31T23:47:39+00:00
fetched_at: 2027-01-01T06:49:52.592163+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "把真正的 Linux kernel 編譯成 WebAssembly，讓 Linux 能在瀏覽器或沙箱裡直接跑。 **Why** 過去如 v86 是模擬整台電腦，較重也較慢；需要更輕量的方式在瀏覽器與伺服器端安全執行程式碼。 **How** unkernel 讓 syscall 直接由以原生 WASM 形式執行的 kernel 處理，而不是模擬完整硬體。 **What** unkernel 由 Nitro、H3、UnJS 的作者 Pooya Parsa 於 11 月推出。unkernel-rs 提供 Rust 與 Python 套件，以 Wasmtime 執行 Linux 7.x micro-VM，Simon Willison 用 uv 一行指令跑出 `uname -a`（Linux 7.3.4+ aarch64）。Steve Faulkner 的 computerplease 用它在 Cloudflare Durable Objects 內跑極低成本的完整 Linux 機器。"
key_points:
  - "unkernel 與 v86 的差異：不模擬整台電腦，syscall 由原生 WASM 形式的 kernel 直接處理，更小更快"
  - "unkernel-rs（Rust/Python 套件）以 Wasmtime 跑 Linux 7.x micro-VM，可用 `uv run --with unkernel-rs python -c ...` 一行試用"
  - "computerplease（Steve Faulkner）用 unkernel 在 Cloudflare Durable Objects 內跑低成本完整 Linux 機器"
tags: [unkernel, webassembly, sandboxing, linux, wasmtime]
topics: [agents.frameworks, security]
importance: 3
novelty: 4
insight_quality: 3
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## unkernel

把真正的 Linux kernel 編譯成 WebAssembly，讓 Linux 能在瀏覽器或沙箱裡直接跑。

**Why** 過去如 v86 是模擬整台電腦，較重也較慢；需要更輕量的方式在瀏覽器與伺服器端安全執行程式碼。

**How** unkernel 讓 syscall 直接由以原生 WASM 形式執行的 kernel 處理，而不是模擬完整硬體。

**What** unkernel 由 Nitro、H3、UnJS 的作者 Pooya Parsa 於 11 月推出。unkernel-rs 提供 Rust 與 Python 套件，以 Wasmtime 執行 Linux 7.x micro-VM，Simon Willison 用 uv 一行指令跑出 `uname -a`（Linux 7.3.4+ aarch64）。Steve Faulkner 的 computerplease 用它在 Cloudflare Durable Objects 內跑極低成本的完整 Linux 機器。

### 重點
- unkernel 與 v86 的差異：不模擬整台電腦，syscall 由原生 WASM 形式的 kernel 直接處理，更小更快
- unkernel-rs（Rust/Python 套件）以 Wasmtime 跑 Linux 7.x micro-VM，可用 `uv run --with unkernel-rs python -c ...` 一行試用
- computerplease（Steve Faulkner）用 unkernel 在 Cloudflare Durable Objects 內跑低成本完整 Linux 機器

**原文：** [simon-willison](https://simonwillison.net/2026/Dec/31/unkernel/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

unkernel 
unkernel describes itself as "a real Linux kernel, compiled to WebAssembly". It's a new project from Pooya Parsa , who has serious open source credentials as maintainer/creator of Nitro , H3 , and UnJS . 
 I've previously experimented with v86 for running Linux in WebAssembly, but that project emulates an entire computer where unkernel offers a smaller and faster mechanism where syscalls are handled directly by the kernel running as native WASM. 
 The project launched in November but is already attracting a flurry of activity. 
 It works great in a browser, but I'm also excited about its potential application as a robust sandbox for server-side code. 
 unkernel-rs offers a Rust and Python package for running Linux 7.x micro-VMs, using Wasmtime as the WebAssembly engine. 
 Here's a uv one-liner to try that out: 
 uv run --with unkernel-rs python -c '
import unkernel_rs
print(unkernel_rs.Vm().shell("uname -a").stdout_text)'
 
 I get this output: 
 Linux unkernel 7.3.4+ #603f80190af8 SMP Mon Nov 30 11:42:45 UTC 2026 aarch64 Linux 
 I came across unkernel while digging into computerplease by Steve Faulkner, which uses unkernel to run extremely cheap full Linux machines inside Cloudflare's Durable Objects.

 Tags: javascript , linux , python , sandboxing , rust , cloudflare , webassembly , uv

</details>
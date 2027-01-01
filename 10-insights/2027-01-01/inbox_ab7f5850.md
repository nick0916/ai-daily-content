---
id: inbox_ab7f5850
date: 2027-01-01
source_ref: "[[00-inbox/2027-01-01/0647-github-trending-agent-tools-bytedance-deer-flow-88-410-376-1f8b]]"
title: "bytedance/deer-flow ⭐ 88,410(今日 +376)"
url: https://github.com/bytedance/deer-flow
source: github-trending-agent-tools
published_at: 2027-01-01T06:47:15.951660+00:00
fetched_at: 2027-01-01T06:54:02.679061+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓 agent 在沙箱中擁有檔案、記憶與子代理，處理分鐘到小時級的長任務。 **Why** 原文說 DeerFlow 起初是深度研究框架，但社群已把它用在資料管線、投影片與儀表板，因此重寫為更通用的 harness。 **How** 以 LangGraph 與 LangChain 為基底，內建 filesystem、memory、skills 與 sandbox 執行，並可規劃任務、派生 sub-agents。 **What** DeerFlow 2.0 是與 1.x 不共用程式碼的全面重寫，採 MIT 授權，建議以 Docker 啟動於 localhost:2026，並整合 BytePlus 的 InfoQuest 搜尋爬取工具。官方提醒 Gateway 管理員等同主機程式執行權限，部署到伺服器前需先讀安全聲明。"
key_points:
  - "2.0 為全面重寫，與 1.x 不共用程式碼，基於 LangGraph 與 LangChain 建構"
  - "內建 filesystem、memory、skills、sandbox 執行，並能規劃與派生 sub-agents 處理多步驟任務"
  - "運行時工具審批預設停用；Gateway 管理員帳號等同主機程式碼執行權限，部署前需先讀安全聲明"
tags: [agent-harness, deep-research, langgraph, sandbox, open-source]
topics: [agents.frameworks, security]
importance: 3
novelty: 3
insight_quality: 3
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## bytedance/deer-flow ⭐ 88,410(今日 +376)

讓 agent 在沙箱中擁有檔案、記憶與子代理，處理分鐘到小時級的長任務。

**Why** 原文說 DeerFlow 起初是深度研究框架，但社群已把它用在資料管線、投影片與儀表板，因此重寫為更通用的 harness。

**How** 以 LangGraph 與 LangChain 為基底，內建 filesystem、memory、skills 與 sandbox 執行，並可規劃任務、派生 sub-agents。

**What** DeerFlow 2.0 是與 1.x 不共用程式碼的全面重寫，採 MIT 授權，建議以 Docker 啟動於 localhost:2026，並整合 BytePlus 的 InfoQuest 搜尋爬取工具。官方提醒 Gateway 管理員等同主機程式執行權限，部署到伺服器前需先讀安全聲明。

### 重點
- 2.0 為全面重寫，與 1.x 不共用程式碼，基於 LangGraph 與 LangChain 建構
- 內建 filesystem、memory、skills、sandbox 執行，並能規劃與派生 sub-agents 處理多步驟任務
- 運行時工具審批預設停用；Gateway 管理員帳號等同主機程式碼執行權限，部署前需先讀安全聲明

**原文：** [github-trending-agent-tools](https://github.com/bytedance/deer-flow)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks that could take minutes to hours.

Official Website

Sister Projects

BytePlus Agent Plan

InfoQuest

One-Line Agent Setup

Quick Start

From Deep Research to Super Agent Harness

Guides

Recommended Models

More Documentation

⚠️ Security Notice

Contributing

License

Acknowledgments

Star History

Key Contributors

English | 中文 | 日本語 | Français | Русский | Português | 한국어

 

On February 28th, 2026, DeerFlow claimed the 🏆 #1 spot on GitHub Trending following the launch of version 2. Thanks a million to our incredible community — you made this happen! 💪🔥

DeerFlow ( D eep E xploration and E fficient R esearch Flow ) is an open-source super agent harness that orchestrates sub-agents , memory , and sandboxes to do almost anything — powered by extensible skills .

Note

DeerFlow 2.0 is a ground-up rewrite. It shares no code with v1. If you're looking for the original Deep Research framework, it's maintained on the 1.x branch — contributions there are still welcome. Active development has moved to 2.0.

Learn more and see real demos on our official website .
The landing-page case studies open as allowlisted, read-only showcases without requiring a sign-in.

DeerFlow has newly integrated the intelligent search and crawling toolset independently developed by BytePlus — InfoQuest (supports free online experience)

If you use Claude Code, Codex, Cursor, Windsurf, or another coding agent, you can hand it the setup instructions in one sentence:

That prompt is intended for coding agents. It tells the agent to clone the repo if needed, choose Docker when available, and stop with the exact next command plus any missing config the user still needs to provide.

Then start DeerFlow with Docker (recommended) or run it locally:

The local commands use the pnpm version pinned in frontend/package.json . If a
different global pnpm is on PATH , they use Corepack when available; otherwise
they report the version mismatch before installing frontend dependencies.

Run make doctor after setting model credentials. It reports obvious placeholder
API keys as incomplete configuration; replace them with real keys before testing
model calls.

Open http://localhost:2026 .

DeerFlow started as a Deep Research framework — and the community ran with it. Since launch, developers have pushed it far beyond research: building data pipelines, generating slide decks, spinning up dashboards, automating content workflows. Things we never anticipated.

That told us something important: DeerFlow wasn't just a research tool. It was a harness — a runtime that gives agents the infrastructure to actually get work done.

So we rebuilt it from scratch.

DeerFlow 2.0 is no longer a framework you wire together. It's a super agent harness — batteries included, fully extensible. Built on LangGraph and LangChain, it ships with everything an agent needs out of the box: a filesystem, memory, skills, sandbox-aware execution, and the ability to plan and spawn sub-agents for complex, multi-step tasks.

Use it as-is. Or tear it apart and make it yours.

Each guide is the full reference for its topic. Open the one you need.

DeerFlow is model-agnostic — it works with any LLM that implements the OpenAI-compatible API. That said, it performs best with models that support:

DeerFlow can execute commands and read and write files. It is designed to run in a local trusted environment, and a Gateway admin account is equivalent to code execution on the host. Before you deploy it on a server or expose it to a network, read the full Security Notice and SECURITY.md .

Runtime tool approval is disabled by default. The Gateway warns at startup when it is disabled. See Skills & Tools for configuration.

We welcome contributions! Please see CONTRIBUTING.md for development setup, workflow, and guidelines.

This project is open source and available under the MIT License .

DeerFlow is built upon the incredible work of the open-source community. We are deeply grateful to all the projects and contributors whose efforts have made DeerFlow possible. Truly, we stand on the shoulders of giants.

We would like to extend our sincere appreciation to the following projects for their invaluable contributions:

These projects exemplify the transformative power of open-source collaboration, and we are proud to build upon their foundations.

A heartfelt thank you goes out to the core authors of DeerFlow , whose vision, passion, and dedication have brought this project to life:

Your unwavering commitment and expertise have been the driving force behind DeerFlow's success. We are honored to have you at the helm of this journey.

LLM Space - Meet our secret weapon behind DeerFlow — one desktop tool to prototype agent ideas, inspect each harness step, replay failures, and benchmark performance.

One key for LLMs, Seedream images/slides & Seedance 2.5 video

BytePlus Agent Plan

中国大陆地区请点击这里

All configuration options, providers and manual setup: Configuration

Docker details, sizing, upgrades, startup modes and production deployment: Running the Application

Upgrading a custom Redis checkpoint cache prefix: Redis checkpoint history cache upgrade

Running on a server or exposing it beyond localhost: read the Security Notice first

Long context windows (100k+ tokens) for deep research and multi-step tasks

Reasoning capabilities for adaptive planning and complex decomposition

Multimodal inputs for image understanding and video comprehension

Strong tool-use for reliable function calling and structured outputs

Install.md - Setup instructions written for coding agents

Configuration Reference - Every config.yaml option

Backend Architecture - Backend architecture and API reference

Conversation Sharing - Expiring snapshots, file links and previews, and workspace copies

Architecture Overview - How the services fit together

Contributing Guide - Development environment, workflow and tests

Changelog - Release notes

LangChain : Their exceptional framework powers our LLM interactions and chains, enabling seamless integr

</details>
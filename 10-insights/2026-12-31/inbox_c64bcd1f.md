---
id: inbox_c64bcd1f
date: 2026-12-31
source_ref: "[[00-inbox/.../inbox_c64bcd1f]]"
title: "yushui2022/Moltskin-Browser ⭐ 2,799(今日 +520)"
url: https://github.com/yushui2022/Moltskin-Browser
source: github-trending-agent-tools
published_at: 2026-12-31T00:06:34.032743+00:00
fetched_at: 2026-12-31T00:35:55.863649+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "開源的反指紋瀏覽器，讓 AI 代理在隔離的瀏覽器 profile 中操作。 **Why** 多帳號操作需要每個視窗各自擁有獨立的指紋、cookie 與代理環境。 **How** 基於修補過的 Chromium 159，在 C++ 層實作 OS、GPU、字型、Canvas 等指紋隔離；本機 FastAPI daemon 綁定 127.0.0.1 提供服務，並有 MCP server（`moltskin-mcp`）與 Python/Node SDK。 **What** 可用 `claude mcp add moltskin` 接入 Claude Code，也支援 Codex、Cursor、Playwright 等；MIT 授權，無雲端帳號與遙測；GitHub 星數 2,799，今日 +520。"
key_points:
  - "基於修補過的 Chromium 159，每個視窗有獨立的 OS/GPU/字型/Canvas 指紋、cookie 與代理"
  - "提供 `moltskin-mcp` MCP server（`claude mcp add moltskin`）與 Python/Node SDK（`launch_browser`）"
  - "本機 FastAPI daemon 綁定 127.0.0.1，無雲端帳號、無遙測，MIT 授權；GitHub 星數 2,799，今日 +520"
tags: [anti-detect-browser, mcp, playwright, multi-account, open-source]
topics: [agents.mcp, agents.coding_agents]
importance: 2
novelty: 3
insight_quality: 2
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## yushui2022/Moltskin-Browser ⭐ 2,799(今日 +520)

開源的反指紋瀏覽器，讓 AI 代理在隔離的瀏覽器 profile 中操作。

**Why** 多帳號操作需要每個視窗各自擁有獨立的指紋、cookie 與代理環境。

**How** 基於修補過的 Chromium 159，在 C++ 層實作 OS、GPU、字型、Canvas 等指紋隔離；本機 FastAPI daemon 綁定 127.0.0.1 提供服務，並有 MCP server（`moltskin-mcp`）與 Python/Node SDK。

**What** 可用 `claude mcp add moltskin` 接入 Claude Code，也支援 Codex、Cursor、Playwright 等；MIT 授權，無雲端帳號與遙測；GitHub 星數 2,799，今日 +520。

### 重點
- 基於修補過的 Chromium 159，每個視窗有獨立的 OS/GPU/字型/Canvas 指紋、cookie 與代理
- 提供 `moltskin-mcp` MCP server（`claude mcp add moltskin`）與 Python/Node SDK（`launch_browser`）
- 本機 FastAPI daemon 綁定 127.0.0.1，無雲端帳號、無遙測，MIT 授權；GitHub 星數 2,799，今日 +520

**原文：** [github-trending-agent-tools](https://github.com/yushui2022/Moltskin-Browser)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

# yushui2022/Moltskin-Browser ⭐ 2,799(今日 +520)

Open-source anti-detect fingerprint browser built on patched Chromium — isolated profiles, proxies & local runtime for AI agents (Claude, GPT/Codex, Antigravity & MCP).

Features

Downloads ( v1.0.21 )

AI Agents, MCP & Playwright

Documentation

Community

License & Compliance

Open-Source Anti-Detect Fingerprint Browser for Multi-Account & AI Agents

 

 

 English · 简体中文 · Français 

 Website · Tutorials · Features · Downloads · AI & MCP · Docs · Discord · Community 

Moltskin is a local-first, MIT open-source anti-detect fingerprint browser built on patched Chromium 159 . Each window runs in an isolated profile directory with its own coherent hardware/OS fingerprint, cookies, and proxy — designed both for visual multi-account operations and as a profile-isolated browser for Antigravity, Claude Code, Codex, Cursor, and Playwright .

🤖 Using with Antigravity ( agy ), Claude Code, or Codex (Zero-GUI)? Paste this prompt to your AI agent: "Clone https://github.com/yushui2022/Moltskin-Browser , read docs/AI_QUICKSTART.md to install the prebuilt kernel & background daemon, and set up isolated browser profiles for my tasks." — AI Jump Links : AI Zero-GUI Quickstart & Posting Playbook · SKILL.md · llms.txt

 

Only want the underlying anti-detect Chromium kernel (no panel, no daemon)? Download prebuilt standalone binaries for macOS arm64 / macOS x64 / Windows x64 / Linux x64 and pass --moltskin-* flags (or generate coherent flags with moltskin kernel-args --os windows --seed 1000 ) directly into Playwright, Puppeteer, DrissionPage, Go, or Rust — see Standalone Kernel Guide & CLI Flag Reference .

Connect Antigravity , Claude Code , Codex , DeepSeek Harness ( dsh ) , Pi , Oh My Pi ( omp ) , OpenCode , Gemini CLI , Amp , Copilot CLI , Cursor , Windsurf , Cline , Roo/Kilo/Kiro/Droid/Kimi/Goose , Playwright , browser-use , or Stagehand to isolated Moltskin profiles:

To reuse your own SKILL.md files in the built-in Side Agent, open Local skills beside the message box. Choose a repository or paste its path, scan it, select trusted skills and save. Start a message with $weekly-report to use that skill explicitly. Local skill format, model visibility and limits

Issues, feature suggestions, and Pull Requests are very welcome at GitHub Issues and Discussions — please read CONTRIBUTING.md before opening a PR. Moltskin will remain permanently open-source with zero paid add-ons , built and maintained together with the community.

 

Group Rules : Open-source technical discussion only (Chromium patches, fingerprint isolation, Agent/MCP workflows, and bug reports). Selling accounts, advertising proxies/VPNs, peddling paid repacks, or unlawful usage is strictly prohibited.

Thanks to the LINUX DO community for open-source discussion and feedback.

MIT License — see LICENSE , NOTICE , and TRADEMARK.md .

C++ Kernel Fingerprint Isolation : Built on Chromium 159.0.8154.113 with 10 orthogonal C++ patches ( 41/41 native capability probes) — per-window OS/GPU/screen/font/Canvas/WebAudio profiles, coherent random hardware sampling without replacement, and WebRTC leak protection (while keeping the optional Personal Browser 100% native).

Smart Proxy Pool, Pre-Proxy Chaining & Geo-Alignment : Paste SOCKS5 / HTTP(S) links, vendor curl commands, Clash/Mihomo listeners: YAML, or port ranges ( 127.0.0.1:42001-42020 ) directly; supports custom pre-proxy chaining (e.g. local Clash → residential IP without TUN/system proxy), dynamic IP rotation URLs, exit-IP duplicate warnings, and automatic timezone/language alignment.

Zero-Extension Native Chrome Translate : Built-in address-bar and right-click full-page translation ( Replace or Bilingual view) with local SQLite caching, routed strictly through each window's bound proxy without altering navigator.language or Accept-Language .

Batch Operations & 1-Click Migration : Batch proxy/tag/startup/cache tools, extension auto-mount, local encrypted credential Vault with 2FA TOTP autofill, multi-window Synchronizer, Excel/CSV/AdsPower/BitBrowser import, and AdsPower / BitBrowser Local API compatibility bridges.

Built-In & External AI Control : Multi-provider API switcher ( Import API-Key ) and Side Agent with human-approval gates for sensitive actions, plus moltskin-browser CLI, moltskin-mcp , and 3-line Playwright / browser-use / Stagehand CDP integration.

100% Local-First & Permanently Free : FastAPI local daemon on 127.0.0.1 ( 23 Modular APIRouters ) backed by SQLite WAL and OS Keychain / Windows DPAPI secret encryption — no cloud account, no telemetry, and no paid tiers or in-app purchases.

Zero-GUI AI Playbook : Giving this repo directly to an AI agent to bootstrap, create profiles/proxies, and draft/publish posts? Point it to docs/AI_QUICKSTART.md .

Skill & CLI ( moltskin-browser ) : Install from Settings → Import API-Key or run moltskin-browser install-skills --with-mcp (see SKILL.md & CLI Reference ).

MCP Server ( moltskin-mcp ) : claude mcp add moltskin -- /path/to/Moltskin-Browser/.venv/bin/moltskin-mcp

Python / Node SDK ( pip install moltskin / npm i moltskin ) : from moltskin import launch_browser with launch_browser ( profile = "store-us-1" , proxy = "socks5://user:pass@host:port" ) as browser : print ( browser . cdp_url ) # Connect via Playwright, browser-use, Stagehand, or CDP 

Discord Community : Join our official Discord server at discord.gg/KaRR3RXVB for real-time discussion, Agent/MCP workflows, and release updates.

QQ & WeChat Groups : Scan below for technical discussion and feedback — QQ Group ( 1107954733 , never expires) or WeChat Group 3 (WeChat Groups 1 & 2 are full; if the WeChat QR code expires, join the QQ Group or open an Issue for a refreshed invite):

Lawful Use & No Network Service : Intended for browser privacy research, multi-environment QA, and compliant automation. Do not use in violation of local laws. Moltskin is a local browser manager and provides no VPN, proxy, or network circumvention service (and includes no CAPTCHA bypass tools).

Trademark & Official Releases : The MIT License covers source code only and does not grant rights to the Moltskin name or logo ( TRADEMARK.md ). Offi

</details>
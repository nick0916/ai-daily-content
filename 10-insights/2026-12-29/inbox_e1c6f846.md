---
id: inbox_e1c6f846
date: 2026-12-29
source_ref: "[[00-inbox/2026-12-29/1319-claude-mem-releases-v18-1-0-52ba]]"
title: "v18.1.0"
url: https://github.com/thedotmack/claude-mem/releases/tag/v18.1.0
source: claude-mem-releases
published_at: 2026-12-29T05:58:46+00:00
fetched_at: 2026-12-29T13:56:21.256627+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓 claude-mem 的記憶不再被數量上限靜默截斷，並可把 Personal AI 故事轉成短片。 **Why** 規則、工具與 graph 節點被計數上限切掉時，使用者無從察覺；各 agent 的記憶支援也不一致。 **How** 第三層漏掉的記憶會自動重新觀察，依錯過的回合編號歸檔，無每日上限或等待；規劃類限制必須附來源，CLAUDE.md 的規則只有在使用者原文明確要求時才算數。 **What** Gemini 與 Codex 也能使用 Top of Mind；新增 Wafer observer preset；history replay、TITANS backfill 與 `import chats --apply` 改為使用設定的 observer，不再預設 Ollama；並修補多項隱私與安全問題。"
key_points:
  - "第三層漏掉的記憶會自動重新觀察，無每日上限，並依錯過的回合編號歸檔"
  - "Gemini 與 Codex 加入 Top of Mind；規則與工具不再被計數上限截斷"
  - "隱私修補：匯入 Top-of-Mind graph 時移除文字與機密，Bash 輸出截斷前先刪除私人文字"
tags: [memory, claude-mem, privacy, observers, top-of-mind]
topics: [agents.coding_agents, security]
importance: 3
novelty: 3
insight_quality: 3
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## v18.1.0

讓 claude-mem 的記憶不再被數量上限靜默截斷，並可把 Personal AI 故事轉成短片。

**Why** 規則、工具與 graph 節點被計數上限切掉時，使用者無從察覺；各 agent 的記憶支援也不一致。

**How** 第三層漏掉的記憶會自動重新觀察，依錯過的回合編號歸檔，無每日上限或等待；規劃類限制必須附來源，CLAUDE.md 的規則只有在使用者原文明確要求時才算數。

**What** Gemini 與 Codex 也能使用 Top of Mind；新增 Wafer observer preset；history replay、TITANS backfill 與 `import chats --apply` 改為使用設定的 observer，不再預設 Ollama；並修補多項隱私與安全問題。

### 重點
- 第三層漏掉的記憶會自動重新觀察，無每日上限，並依錯過的回合編號歸檔
- Gemini 與 Codex 加入 Top of Mind；規則與工具不再被計數上限截斷
- 隱私修補：匯入 Top-of-Mind graph 時移除文字與機密，Bash 輸出截斷前先刪除私人文字

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v18.1.0)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Personal AI stories & short films 
 
 Share stories on my-space.ai cleaned up or as they are, and turn a story into a short film drawn by your own Claude. ( #8363 , #8377 ) 
 Better Personal AI defaults: Plays the public YouTube upload of the film, reads "family excluded" as a no, classifies 24-hour times and time ranges cleanly, and adds first entries under existing section wording. ( #8354 , #8358 , #8360 , #8384 ) 
 
 Top of mind & memory quality 
 
 Layer 3 re-observation: Real memory misses now re-observe automatically through your configured observer with no daily cap or wait, and file under the missed turn by number. ( #8244 , #8356 , #8364 , #8369 ) 
 No silent count cuts & broader agent support: Rules, tools, and graph nodes are no longer cut off by count limits, and Gemini and Codex both get Top of Mind. ( #8385 ) 
 Source-attributed rules & limits: Planned-work limits require a source, observations record whose limit they capture, and rules in CLAUDE.md only count as yours where your own words ask for them. ( #8366 , #8373 ) 
 
 TeamBrain, multi-client parity & observers 
 
 TeamBrain Phase 2C parity: Consistent My Work and TeamBoard behavior across Windsurf and OpenClaw, with OpenClaw sending the local API token on TeamBrain requests and no longer creating an exclusive plugins.allow list on install. ( #8081 , #8350 , #8379 , #8382 ) 
 Observer reliability & presets: Added a Wafer preset for OpenAI-compatible observers, auto-fallback to models_cache.json when Codex rejects a configured model, and history replay / TITANS backfill / import chats --apply now always use your configured observer instead of assuming Ollama. ( #8362 , #8370 , #8371 , #8393 ) 
 
 Privacy, security & reliability fixes 
 
 Stronger privacy & origin guards: Strips text and secrets from imported Top-of-Mind graphs, removes private text from saved Bash output before truncating, keeps replies to wholly private prompts out of summaries, and guards semantic context and transcript endpoints against foreign browser origins. ( #8331 , #8332 , #8381 , #8391 , #8392 ) 
 Installer & updater hardening: Validates staged dependencies before stopping a working install, honors configured proxies when downloading Bun and uv , tolerates short Windows locks after probing Bun, distinguishes first installs from updates when Bun setup aborts, and keeps Cloud Sync approval visible during onboarding. ( #7606 , #7639 , #7817 , #8138 , #8305 , #8306 ) 
 Search, timeline & client fixes: Fixes cost-report completion accounting, worktree task closing, Unicode ? file pattern matching, Windows forward-slash and composed/decomposed search highlighting, GitHub line-anchor file lookups, Endless Mode compaction in Claude Code, and Hermes/account-switch worker recovery. ( #8326 – #8345 , #8352 , #8353 , #8361 , #8368 , #8374 , #8376 , #8378 , #8383 , #8386 , #8389 , #8390 , #8395 )

</details>
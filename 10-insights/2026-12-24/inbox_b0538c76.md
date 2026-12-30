---
id: inbox_b0538c76
date: 2026-12-24
source_ref: "[[00-inbox/2026-12-24/1319-claude-mem-releases-v17-20-4-93e9]]"
title: "v17.20.4"
url: https://github.com/thedotmack/claude-mem/releases/tag/v17.20.4
source: claude-mem-releases
published_at: 2026-12-24T19:37:05+00:00
fetched_at: 2026-12-29T13:56:56.279584+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Pi 在設定 HTTP proxy 時恢復本機 worker 的存檔功能，本機請求改為跳過 proxy。 **Why** Pi 把連向本機 worker 的請求交給 proxy，proxy 連不到時 prompt、tool call 與 summary 都不會被儲存，也不會新增記憶。 **How** 送往本機的請求跳過 proxy，其他請求仍走 proxy。 **What** claude-mem v17.20.4 發布，這是 17.20.3 中 Pi 端的對應修正（#8037）；同版也新增 Replicate、RubyGems、Netlify、Brevo 與 Airtable 金鑰的遮蔽，手動儲存的記憶下一個 session 即可出現，並修正多項 code outline 與 standup 問題。"
key_points:
  - "送往本機的請求跳過 proxy，其他請求仍使用 proxy；這是 17.20.3 中 OMP 與 Pi 修正的 Pi 端部分（#8037，由 @socaseinpoint 提出）"
  - "新增遮蔽 Replicate API token、RubyGems API key、Netlify token、Brevo API 與 SMTP 金鑰、Airtable personal access token（#8025 至 #8033）"
  - "手動儲存的記憶會在下一個 session 出現（#7968，由 @ajsai47 提出）"
tags: [proxy, secret-redaction, pi-integration, release-notes]
topics: [security, agents.coding_agents]
importance: 2
novelty: 1
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## v17.20.4

Pi 在設定 HTTP proxy 時恢復本機 worker 的存檔功能，本機請求改為跳過 proxy。

**Why** Pi 把連向本機 worker 的請求交給 proxy，proxy 連不到時 prompt、tool call 與 summary 都不會被儲存，也不會新增記憶。

**How** 送往本機的請求跳過 proxy，其他請求仍走 proxy。

**What** claude-mem v17.20.4 發布，這是 17.20.3 中 Pi 端的對應修正（#8037）；同版也新增 Replicate、RubyGems、Netlify、Brevo 與 Airtable 金鑰的遮蔽，手動儲存的記憶下一個 session 即可出現，並修正多項 code outline 與 standup 問題。

### 重點
- 送往本機的請求跳過 proxy，其他請求仍使用 proxy；這是 17.20.3 中 OMP 與 Pi 修正的 Pi 端部分（#8037，由 @socaseinpoint 提出）
- 新增遮蔽 Replicate API token、RubyGems API key、Netlify token、Brevo API 與 SMTP 金鑰、Airtable personal access token（#8025 至 #8033）
- 手動儲存的記憶會在下一個 session 出現（#7968，由 @ajsai47 提出）

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v17.20.4)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Pi saves your work again behind an HTTP proxy 
 
 Pi reaches the local worker directly when a proxy is set. With HTTP_PROXY or Pi's own httpProxy setting, the Pi extension asked the proxy for the worker on your own machine. If the proxy could not reach it, no prompt, tool call or summary was saved and no memory was added. Requests to this machine now skip the proxy; everything else still uses it. This is the Pi side of the fix in 17.20.3. ( #8037 by @socaseinpoint ) 
 
 More secrets are redacted before they are stored 
 
 Replicate API tokens. ( #8029 by @KhadeerBasha1232 ) 
 RubyGems API keys. ( #8025 by @KhadeerBasha1232 ) 
 Netlify tokens. ( #8027 by @KhadeerBasha1232 ) 
 Brevo API and SMTP keys. ( #8031 by @KhadeerBasha1232 ) 
 Airtable personal access tokens. ( #8033 by @KhadeerBasha1232 ) 
 
 Memory, search and rules 
 
 A memory you save by hand appears in the very next session. ( #7968 by @ajsai47 ) 
 Searching by concept returns only matching observations, no longer every summary and prompt in the project. ( #7976 by @mmoore950 ) 
 Rules tied to files also match when your prompt puts the path in bold or italics. ( #8035 by @mmoore950 ) 
 File history shows the right icons for security observations. ( #8023 by @KhadeerBasha1232 ) 
 
 Integrations 
 
 OMP connects and sends the local API token when the worker listens on 0.0.0.0 or :: . ( #8019 by @KhadeerBasha1232 ) 
 Cowork finds the cloud sync token when settings.json keeps its keys in env . ( #8021 by @KhadeerBasha1232 ) 
 
 Code outlines and symbol search 
 
 Searching for Store::reset finds the method in Rust and PHP projects. ( #8034 by @mmoore950 ) 
 A type alias shows the type it stands for. ( #7971 by @LeviReisJs ) 
 Haskell functions after let or a nested comment are listed once. ( #7972 by @LeviReisJs ) 
 Methods of a Scala companion object can be opened by name. ( #7973 by @LeviReisJs ) 
 Methods of generic Go and Rust types open by the plain type name. ( #7979 by @LeviReisJs ) 
 Swift subscripts are listed. ( #7982 by @LeviReisJs ) 
 Methods of an anonymous class are no longer listed under the class around it. ( #7977 by @LeviReisJs ) 
 A local function no longer hides a method with the same name. ( #7978 by @LeviReisJs ) 
 Haskell bindings without arguments and operators are listed. ( #7980 by @LeviReisJs ) 
 Scala givens and extensions are listed with their methods. ( #7981 by @LeviReisJs ) 
 Methods in a Ruby Struct or Class block stay inside its constant. ( #7983 by @LeviReisJs ) 
 
 Skills 
 
 Installing a mode keeps the rest of your settings.json . ( #8001 by @KhadeerBasha1232 ) 
 owner-goals reads and writes prompts as UTF-8 on Windows. ( #7974 by @mmoore950 ) 
 owner-goals keeps quotes in Russian, Greek, Japanese and other non-Latin scripts. ( #7975 by @mmoore950 ) 
 owner-goals hides only its prompts folder from git. ( #7997 by @KhadeerBasha1232 ) 
 The agent cost report counts what you type in Codex. ( #8036 by @mmoore950 ) 
 The agent cost report matches label keywords as whole words. ( #8015 by @KhadeerBasha1232 ) 
 The agent cost report counts a git revert that follows another command. ( #8007 by @KhadeerBasha1232 ) 
 The agent cost report reads transcripts from CLAUDE_CONFIG_DIR and CODEX_HOME . ( #8009 by @KhadeerBasha1232 ) 
 standup keeps headings inside the message that holds them. ( #7985 by @KhadeerBasha1232 ) 
 standup stops watching when a summation closes the room. ( #7987 by @KhadeerBasha1232 ) 
 standup keeps the old chat when its file has no .md ending. ( #7989 by @KhadeerBasha1232 ) 
 standup marks the current worktree when run from a subfolder. ( #7991 by @KhadeerBasha1232 ) 
 standup counts edits to untracked files and files with non-ASCII names. ( #7993 by @KhadeerBasha1232 ) 
 standup accepts a message that starts with -- . ( #7995 by @KhadeerBasha1232 ) 
 translate-readme keeps the closing fence of a final code block. ( #8003 by @KhadeerBasha1232 )

</details>
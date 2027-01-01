---
id: inbox_ae9a4d89
date: 2026-12-29
source_ref: "[[00-inbox/2026-12-29/0648-hackernews-show-hn-trapman-endless-honeypot-maze-fo-8043]]"
title: "Show HN: Trapman – Endless honeypot maze for AI attack agents like ARTEX"
url: https://github.com/colombo-77/trapman
source: hackernews
published_at: 2026-12-29T11:30:35+00:00
fetched_at: 2027-01-01T06:51:38.756430+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用純數學運算即時生成無限假伺服器迷宮，耗盡 AI 攻擊代理的 token。 **Why** 作者看到 AI 攻擊代理 ARTEX 後，想建一個讓它一直探索、拖慢速度並燒光 token 的環境。 **How** 所有假資料都由一個可重設的 secret 即時算出，不儲存假內容；同樣請求永遠得到同樣回應。不使用 AI 模型、不呼叫 LLM API，以 Node server 執行並記錄 log，攻擊者碰到未設定的請求時可設定自動新增端點。 **What** 開源專案 Trapman（honeytrap + tarpit + maze），提供假資料庫、郵件伺服器、銀行 log、加密錢包等誘餌。作者自測一次 ARTEX 走過 1329 個不存在的伺服器、「破解」259 組密碼，所有測試共耗 4.1B tokens；兩次測試共約 4700 個假伺服器，且 ARTEX 的報告未指出它是 honeypot。作者自述以 Sonnet 5.6 與 Opus 5.6 協助開發。"
key_points:
  - "以單一 secret 做確定性運算即時生成假環境，不存內容、不用 LLM"
  - "作者自測：ARTEX 走過 1329 個假伺服器、破解 259 組密碼、消耗 4.1B tokens"
  - "兩次測試共約 4700 個假伺服器、3200 個被「攻破」、6124 個密碼保險庫，ARTEX 報告未識破 honeypot"
tags: [honeypot, tarpit, ai-attack-agent, defensive-security, open-source]
topics: [security]
importance: 3
novelty: 4
insight_quality: 3
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## Show HN: Trapman – Endless honeypot maze for AI attack agents like ARTEX

用純數學運算即時生成無限假伺服器迷宮，耗盡 AI 攻擊代理的 token。

**Why** 作者看到 AI 攻擊代理 ARTEX 後，想建一個讓它一直探索、拖慢速度並燒光 token 的環境。

**How** 所有假資料都由一個可重設的 secret 即時算出，不儲存假內容；同樣請求永遠得到同樣回應。不使用 AI 模型、不呼叫 LLM API，以 Node server 執行並記錄 log，攻擊者碰到未設定的請求時可設定自動新增端點。

**What** 開源專案 Trapman（honeytrap + tarpit + maze），提供假資料庫、郵件伺服器、銀行 log、加密錢包等誘餌。作者自測一次 ARTEX 走過 1329 個不存在的伺服器、「破解」259 組密碼，所有測試共耗 4.1B tokens；兩次測試共約 4700 個假伺服器，且 ARTEX 的報告未指出它是 honeypot。作者自述以 Sonnet 5.6 與 Opus 5.6 協助開發。

### 重點
- 以單一 secret 做確定性運算即時生成假環境，不存內容、不用 LLM
- 作者自測：ARTEX 走過 1329 個假伺服器、破解 259 組密碼、消耗 4.1B tokens
- 兩次測試共約 4700 個假伺服器、3200 個被「攻破」、6124 個密碼保險庫，ARTEX 報告未識破 honeypot

**原文：** [hackernews](https://github.com/colombo-77/trapman)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

So I looked at ARTEX and was shocked. I was thinking, what if I can build an infra world that unravels on the fly for attackers like ARTEX to keep them busy, slow them down and eat up all their tokens. So I built Trapman. Trapman is a very straight forward honeytrap+tarpit+maze. It waits for an attacker to visit and start exploring, then it will give it few bait, some hints of a password with old hash, or accidentally exposed email server or a database secret. The attacker will consume it and look for the next step, Trapman will simulate another subdomain and a server and let the attacker explore that. Trapman can spin up databases, email servers, bank logs, crypto wallets and many other “lucrative” endpoints attackers like ARTEX would love to explore and it can send the attacker in an endless rabbit hole. My last test showed ARTEX went through 1329 “servers” that did not exist, “cracked” 259 passwords on 9 servers, collected 4 parts of a sharded crypto wallet key that led nowhere. During all my tests, ARTEX consumed 4.1B Tokens. How it works is, all the data is computed from one secret, which can be reset. It runs on a Node server and keeps a log. Fake content is never stored. No dependencies, No AI models, No API calls to LLMs, purely maths and logic and the same request always gets the same answer. Everything is computed realtime as the request come. If the attacker pokes requests that we don’t have already setup, Trapman can be configured to spin up select endpoints for the attacker to see for the next time. Attackers could of course look at how this work and adapt and so will we. Across two runs in tests, ARTEX went through 4700 fake servers, broken into 3200 fake servers, 232 “findings” and found 6124 password vaults and did not call anything suspicious for being a honeypot in its report. I ran ARTEX myself against Trapman on my own servers. Of course, this was built with my two sidekicks, Sonnet 5.6 & Opus 5.6. All instructions how to spin an instance and try with a built in sim are there on GitHub. https://github.com/colombo-77/trapman So, I would love to see it being used in the real world!

</details>
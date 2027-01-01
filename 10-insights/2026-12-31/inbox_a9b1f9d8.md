---
id: inbox_a9b1f9d8
date: 2026-12-31
source_ref: "[[00-inbox/2026-12-31/0646-infoq-main-symantec-uncovers-mooncrack-a-credential-a801]]"
title: "Symantec Uncovers Mooncrack, a Credential-Stealing Campaign against LiteLLM Gateways and MCP Servers"
url: https://www.infoq.com/news/2026/12/mooncrack-credential-stealing/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: infoq-main
published_at: 2026-12-31T07:07:00+00:00
fetched_at: 2027-01-01T06:50:46.053142+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "有人在掃描並攻擊對外暴露的 LLM 代理閘道與 MCP 工具介面，目標是偷憑證。 **What** Symantec 回報「Mooncrack」行動，針對 LiteLLM proxy 與 MCP tool interface，僅在單一 honeypot、來自單一 IP 被觀測到。攻擊者嘗試 credential spraying、對 AWS metadata 的 SSRF 與 SQL injection，但未執行 payload、也未帶走憑證。建議措施：移除公開的 admin endpoint、強制 IMDSv2、限制 egress。"
key_points:
  - "手法：credential spraying、SSRF 至 AWS metadata、SQL injection"
  - "僅於單一 honeypot、單一 IP 觀測到，未有 payload 執行或憑證外洩"
  - "防禦：admin endpoint 不對外、啟用 IMDSv2、限制出站流量"
tags: [mooncrack, litellm, mcp-security, ssrf, imdsv2]
topics: [security, agents.mcp]
importance: 3
novelty: 3
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## Symantec Uncovers Mooncrack, a Credential-Stealing Campaign against LiteLLM Gateways and MCP Servers

有人在掃描並攻擊對外暴露的 LLM 代理閘道與 MCP 工具介面，目標是偷憑證。

**What** Symantec 回報「Mooncrack」行動，針對 LiteLLM proxy 與 MCP tool interface，僅在單一 honeypot、來自單一 IP 被觀測到。攻擊者嘗試 credential spraying、對 AWS metadata 的 SSRF 與 SQL injection，但未執行 payload、也未帶走憑證。建議措施：移除公開的 admin endpoint、強制 IMDSv2、限制 egress。

### 重點
- 手法：credential spraying、SSRF 至 AWS metadata、SQL injection
- 僅於單一 honeypot、單一 IP 觀測到，未有 payload 執行或憑證外洩
- 防禦：admin endpoint 不對外、啟用 IMDSv2、限制出站流量

**原文：** [infoq-main](https://www.infoq.com/news/2026/12/mooncrack-credential-stealing/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Symantec reported "Mooncrack," a campaign against LiteLLM proxies and MCP tool interfaces, observed on one honeypot from a single IP. The actor attempted credential spraying, SSRF to AWS metadata, and SQL injection. No payloads executed or credentials left. Recommended controls include removing admin endpoints from public access, enforcing IMDSv2, and restricting egress. By Olimpiu Pop

</details>
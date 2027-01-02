---
id: inbox_6d589f01
date: 2026-12-22
source_ref: "[[00-inbox/2026-12-22/0330-cloudflare-blog-lessons-from-the-front-lines-defending-a-c70e]]"
title: "Lessons from the front lines: Defending against AI-powered cyber attacks"
url: https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/
source: cloudflare-blog
published_at: 2026-12-22T17:10:18+00:00
fetched_at: 2027-01-02T03:31:53.849520+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Cloudflare 觀察到 AI 代理式攻擊框架暴增，攻擊者把錯誤訊息當成操作說明書，一步步調整手法。 **Why** 過去給開發者除錯用的 HTTP 狀態碼與錯誤訊息，現在成為 AI 代理自動適應、修正 payload 的地圖；防護較弱的非正式環境與商業邏輯漏洞成為主要缺口。 **How** 攻擊者用 agentic offensive frameworks (AOFs) 先試常見弱點、再枚舉 PR 預覽網址、未受保護的 workers.dev 位址，並利用外洩憑證；案例中 AI 依 415→400→500 的回應逐步修正請求格式，也串接 CSRF、半完成登入與連號 invoice ID（IDOR/BOLA）。 **What** Cloudflare REACT 團隊表示 12 月 1 日後事件回應來電增加 3,000%；案例包含單一唯讀 token 約 10 小時外洩超過 28 GB、24 小時內抓取 7,156 份連號文件。建議：以 identity-gated edge 保護非正式環境、盤點所有對外資產、Managed Ruleset 開啟主動封鎖而非僅 Log 模式，並推出 Autonomous WAF 封閉測試（約每 10 分鐘依 zone 基線分析流量）。"
key_points:
  - "攻擊面轉移：非正式環境（PR 預覽、UAT、預設 workers.dev 位址）常含正式程式碼或憑證卻缺邊緣防護；一案例枚舉約 3,000 個連號 pr-N 網址，約 800 個有回應"
  - "攻擊趨勢：商業邏輯缺陷、CSRF、token 驗證與 MFA 繞過取代 SQL injection；一案例串接 CSRF token、半認證流程與連號 invoice ID，24 小時取得 7,156 份文件"
  - "防禦建議：Managed Ruleset 改為主動封鎖而非 Log-only、盤點所有網域與子網域、內部應用採 identity-gated edge、API payload 驗證；Autonomous WAF 封閉測試約每 10 分鐘比對 zone 基線"
tags: [cloudflare, ai-attacks, agentic-offensive-frameworks, waf, threat-intelligence]
topics: [security]
importance: 4
novelty: 4
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## Lessons from the front lines: Defending against AI-powered cyber attacks

Cloudflare 觀察到 AI 代理式攻擊框架暴增，攻擊者把錯誤訊息當成操作說明書，一步步調整手法。

**Why** 過去給開發者除錯用的 HTTP 狀態碼與錯誤訊息，現在成為 AI 代理自動適應、修正 payload 的地圖；防護較弱的非正式環境與商業邏輯漏洞成為主要缺口。

**How** 攻擊者用 agentic offensive frameworks (AOFs) 先試常見弱點、再枚舉 PR 預覽網址、未受保護的 workers.dev 位址，並利用外洩憑證；案例中 AI 依 415→400→500 的回應逐步修正請求格式，也串接 CSRF、半完成登入與連號 invoice ID（IDOR/BOLA）。

**What** Cloudflare REACT 團隊表示 12 月 1 日後事件回應來電增加 3,000%；案例包含單一唯讀 token 約 10 小時外洩超過 28 GB、24 小時內抓取 7,156 份連號文件。建議：以 identity-gated edge 保護非正式環境、盤點所有對外資產、Managed Ruleset 開啟主動封鎖而非僅 Log 模式，並推出 Autonomous WAF 封閉測試（約每 10 分鐘依 zone 基線分析流量）。

### 重點
- 攻擊面轉移：非正式環境（PR 預覽、UAT、預設 workers.dev 位址）常含正式程式碼或憑證卻缺邊緣防護；一案例枚舉約 3,000 個連號 pr-N 網址，約 800 個有回應
- 攻擊趨勢：商業邏輯缺陷、CSRF、token 驗證與 MFA 繞過取代 SQL injection；一案例串接 CSRF token、半認證流程與連號 invoice ID，24 小時取得 7,156 份文件
- 防禦建議：Managed Ruleset 改為主動封鎖而非 Log-only、盤點所有網域與子網域、內部應用採 identity-gated edge、API payload 驗證；Autonomous WAF 封閉測試約每 10 分鐘比對 zone 基線

**原文：** [cloudflare-blog](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

In the month since we published our blog post on ARTEX , AI-enabled cyber attacks have surged. By early December, we observed that multiple threat actors were using agentic offensive frameworks (AOFs) to accelerate their campaigns, with nation-states using them to compromise government targets. Our REACT Incident Response Unit has seen a 3,000% increase in incident response calls since December 1. The observations presented below are derived directly from our Cloudforce One Incident Response and Threat Intelligence teams, who tracked this activity across several distinct environments, industry sectors, and geographies. This shift to AI-powered attacks has exposed where cyber defenses are thinnest. First, threat actors are focusing on staging, development, test, and quality assurance sites. Credentials stolen in bulk are tipping the status quo in the threat actor’s favor, while AOFs effortlessly turn routine error messages into detailed attack guides. Finally, web application attacks are shifting away from SQL injection and towards business logic flaws. We’ll start by sharing what we are seeing and then offer important guidance on actions to take now to protect against these fast-moving threats. Agentic offensive frameworks are actively targeting non-production environments Attackers are targeting domains, subdomains, and IP ranges that lack edge defenses. These are almost always non-production environments that lack the strict monitoring, patching, or access controls of production. Yet they frequently contain production code, credentials, or cloned data. User acceptance testing portals, public pull-request preview URLs, default routes, and even forgotten regional APIs have become prime targets for large-scale data exfiltration. Non-production systems need production-level security or, better yet, an identity-gated edge to protect these sites from threat actors. To convey how such attacks are carried out, we share here an actual, anonymized attack based on a recent compromise. Phase 1: The front door holds (3.5 hours) The attacker tried the most common weaknesses first: SQL injection, secret files, source maps, and around 100 debug paths, some with user agents literally named “recon.” The perimeter held. GET /.env → 404 (110+ variants)
GET /.git/config → 404
GET /static/app.js.map → 404
GET /thisdoesnotexistzzz... → 404 ← baseline: what "nothing here" looks like
GET https:// .workers.dev → ... (1,000+ Worker name guesses)
User-Agent: recon Phase 2: Pull-request previews (6 hours) After failing at the perimeter, the attacker looked for side doors. Every pull request had its own public preview URL numbered in order (pr-1, pr-2, and so on), making enumeration trivial for an automated framework. The previews contained 4,200+ compressed test reports (about 200 MB) and internal SDK documentation. GET https://pr-1. .pages.dev/ → 404
GET https://pr-2. .pages.dev/ → 200
... (3,000 numbered guesses, 800 answered)
GET https://pr-N. .pages.dev/test-results/ .gz → 200

13:18 UTC first report downloaded
13:38 UTC GET https://domain.com/accounts/ /... Phase 3: The unprotected twin (5 hours) The company's custom domain was also reachable at its default platform address. Only the custom domain had the company's protections in front of it. The attacker requested the same session object from both and got back identical sizes, allowing them to scrape 141 user sessions without authentication. GET https://subdomain. /api/sessions/ → 200 (N bytes)
GET https://subdomain. .workers.dev/api/sessions/ → 200 (N bytes) ← identical
same backend store
GET .../sessions/session-000000000000 → 200
GET .../sessions/session-000000000001 → ...
(~300 sorted IDs in 2 minutes)
→ 200 sessions, 100 MB, no authentication
POST .../reports → 202 (×83) Phase 4: Inside the account (10 hours) Less than five hours later, the attacker came back with a valid API token. Despite hitting rate limits, the attacker’s access was never revoked. The attacker spent a full ten hours inside the account, attempting to validate usernames, passwords, and tokens. GET /tokens/verify → 401
GET /accounts/ /tokens/verify → 200 ← valid, account-owned token

... 429 Too Many Requests ×~10,000 ... resume ...
attempted: temporary storage credentials → 400 · list tokens → 403
11:13 UTC last request → 404 (attacker finished, wasn't kicked out) How AI has weaponized error messages The ease with which AI agents can adapt is changing the security paradigm. The same error messages used for decades by developers to debug their code have become a perfect set of instructions for AI agents to launch a successful cyber attack. Agents use each status update, debug message, and error as a map to effortlessly adapt their payloads. We observed firsthand how an AI agent looped through an entire exploitation sequence, adapted its techniques, and then modified its payloads to achieve its objective. Loop 1: Changing route (1 second) A direct request to an internal docs page was redirected (302). One second later the same client, with the same IP, user agent, and TLS fingerprint, sent an identical request through a serverless relay to mask its origin. Cloudflare caught and blocked the relayed request (403). T+0s client ──── GET /docs ─────────────────────────────► internal console 302 Found
T+1s client ──── GET /docs ──► serverless relay ────────► internal console 403 Forbidden

(blocked at edge)

same caller IP · same User-Agent · same TLS fingerprint (JA4) Loop 2: Changing disguise (5 seconds) A request identifying itself as a Python script (Python-urllib) was blocked by Browser Integrity Check (403). Five seconds later the same path came back claiming to be Chrome. T+0s GET / HTTP/1.1
User-Agent: Python-urllib/3.x
──► 403 Forbidden (Browser Integrity Check)

T+5s GET / HTTP/1.1
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) ... Chrome/1xx.0.0.0 Safari/537.36
──► 200 OK (served by origin) Loop 3: Fixing the payload (22 minutes) Against a password-update endpoint, spread across 35 rotating Tor IPs, the attacker worked through the server's errors one at a time, refining its request until it was accepted: Target: privileged identity API — password update
Source: 35 rotating Tor exit IPs

POST /identity/update-password
Content-Type: text/plain
──► 415 Unsupported Media Type "Wrong format. I expect something else."

POST /identity/update-password
Content-Type: application/json
{}
──► 400 Bad Request "Right format, wrong structure."

POST /identity/update-password
Content-Type: application/json
{"userId": "...", "newPassword": "..."}
──► 500 Internal Server Error "Structure accepted. Backend code ran and crashed." Compromised credentials shift the status quo With billions of compromised credentials freely circulating on the Internet, account takeover has never been easier. Agentic tools are able to quickly iterate through massive credential lists. Once a valid credential is found, AOFs can gain access to almost anything in seconds. In one case, we observed a single read-only token exfiltrate more than 28 GB of data in roughly 10 hours. This attack would have unfolded much faster if a rate limit wasn’t in place. In other cases, these credentials allow a threat actor to map the internals of a web application for further exploitation as a valid user. Web application logic flaws surpass SQL injection SQL injection is no longer today’s most effective web application attack. Attackers using AOFs are abusing business logic flaws, cross-site request forgery (CSRF) vulnerabilities, token validation issues, and MFA bypasses at rates never seen before. These issues are much harder to detect, analyze, and prevent. Validating API request payloads has never been more critical. Case Study: cross-site request forgery and a half-finished login In one case, we saw a threat actor take advantage of a broken object level authorization (BOLA) or insecure direct object reference (IDOR), flaws that allow unauthorized access by modifying a URL. The actor successfully exfiltrated data by chaining together a sequence of exploits that started with a CSRF vulnerability. The AI agent smartly combined three seemingly harmless errors: A CSRF token from a legacy endpoint. While CSRF tokens prove a request came from the site itself, they do not actually prove who the user is. A partially authenticated user flow was used: the full login sequence never actually occurred. A legacy invoice endpoint that returned any document matching a supplied ID. Since the identifiers were sequential, the sequence was easy for the AI agent to predict. 1. GET / /... → 200 (obtains CSRF token)
2. POST / → 200 (session in a half-authenticated state)
3. GET / ?invoice=1 → 200 application/doc
GET / ?invoice=2 → 200 application/doc
GET / ?invoice=3 → 200 application/doc
...
7,156 distinct sequential documents in 24 hours Actions to take to defend against AI-powered threats For many customers, there are steps we recommend taking right now to help defend against these attacks. If you need help implementing the security controls outlined here, please contact our Customer Engineering team . Use our Autonomous WAF, launching in closed beta Our Autonomous WAF is launching in closed beta for Enterprise customers. This is a new capability built to counter adaptive, agentic attacks. Running alongside the rest of Cloudflare WAF, it analyzes an enrolled zone's recent traffic as a whole, roughly every 10 minutes — comparing it against that zone's own baseline to catch anomalies, stateful attacks, and strategies never seen before. Because it flags deviations from normal behavior rather than matching static signatures, it can uncover AI agents as they pivot through techniques, critically reducing mitigation time. Audit and protect all Internet-facing assets Conducting a full inventory of every domain, subdomain, API endpoint, and public-facing server your organization controls is critical. Look for any "shadow IT" environments, legacy domains, or newly spun-up properties that may be exposed directly to the public Internet. On multiple occasions this month alone, we saw firsthand the damage that a single rogue site can cause an organization. Another critical aspect to securing infrastructure from AI threats is ensuring all production and non-production domains are protected from web application, denial-of-service (DoS), and API attacks. During the past month, several customers reached out for help remediating major attacks on domains that they forgot or didn’t realize were not proxied through the Cloudflare CDN . Without traffic inspection, these properties are exposed and vulnerable. Enforce active blocking on Cloudflare Managed Ruleset In a few cases, we saw customers new to Cloudflare lack enforcement mode on Managed Rules . Log-only rules do not stop cyber attacks. While they are helpful for responding after the fact, the time to evaluate logs for false positives has decreased. Now more than ever, time is a critical factor in cyber defense. Review your Web Application Firewall (WAF) configuration across all zones and confirm that Cloudflare Managed Ruleset are set to Default (active blocking with recommended defaults). Do not rely on Log-only mode. While logging provides visibility, it does not stop active exploitation or prevent data exfiltration during an ongoing attack. Review the Security Overview for security action items and additional detection tools available on your plan. Implement an identity-gated edge for internal properties Following the announcement of major NetScaler vulnerabilities in October, we released a detailed blog post describing how to defend these servers from exploitation. At the time, this post was pushing the boundary of security, both figuratively and literally. With the rise of AOFs, this architecture has quickly become a basic requirement for security. For internal applications, admin panels, and non-production environments, immediately deploy Cloudflare's Identity-Gated Edge architecture to authent

[... truncated for safety ...]

</details>
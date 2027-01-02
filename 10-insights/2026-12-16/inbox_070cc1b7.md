---
id: inbox_070cc1b7
date: 2026-12-16
source_ref: "[[00-inbox/2026-12-16/0330-cloudflare-blog-you-can-t-leak-an-oidc-token-your-worker-4519]]"
title: "You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers"
url: https://blog.cloudflare.com/oidc-workers-bindings/
source: cloudflare-blog
published_at: 2026-12-16T14:00:00+00:00
fetched_at: 2027-01-02T03:31:53.854396+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓 Worker 呼叫外部雲端或 AI 服務時，連 OIDC token 與短效憑證都碰不到，從根本避免外洩。 **Why** 即使 OIDC 用短效 token 取代靜態金鑰，處理交換的程式碼（應用或 egress proxy）記憶體中仍持有 OIDC JWT 與外部服務回傳的暫時憑證，可能因意外記錄、SSRF／redirect 重放、供應鏈或 prompt injection 外洩。 **How** 以 capability binding 讓簽章、token 交換與快取都在 Worker isolate 之外完成，Worker 只拿到受限的 fetch()；呼叫前先驗證目的地（僅限 HTTPS、無自訂埠與 userinfo、須在供應商 allowlist），並設 redirect: manual、剝除呼叫端的 Authorization 與 x-api-key 等標頭，再由 runtime 簽章轉發。 **What** Cloudflare Workers 開放測試兩種新 binding：federated_credentials 支援 AWS（自動 SigV4 簽章）、Google Cloud、Anthropic、OpenAI；oidc_tokens 則以 getToken() 回傳原始 OIDC JWT，適用自訂供應商，建議放在獨立 gateway Worker 並透過 Service binding 呼叫。文中 JWT 有效期為五分鐘，原文後段被截斷。"
key_points:
  - "federated_credentials 支援 AWS、Google Cloud、Anthropic、OpenAI；Worker 不需儲存長效 API 金鑰，也不會持有 OIDC JWT 或供應商憑證"
  - "安全機制：呼叫前驗證目的地並限 HTTPS、redirect: manual、剝除呼叫端的認證標頭與 query 簽章，避免 302 導致憑證被重放至攻擊者網域"
  - "oidc_tokens 會把原始 JWT 放入 Worker 記憶體，應隔離在獨立 gateway Worker（workersDev: false）經 Service binding 使用；Entra ID 需設 alg: RS256，預設為 ES256"
tags: [cloudflare-workers, oidc, credential-management, egress-proxy, ai-agent-security]
topics: [security, agents.frameworks]
importance: 4
novelty: 4
insight_quality: 5
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## You can't leak an OIDC token your Worker never sees: OIDC bindings for Workers

讓 Worker 呼叫外部雲端或 AI 服務時，連 OIDC token 與短效憑證都碰不到，從根本避免外洩。

**Why** 即使 OIDC 用短效 token 取代靜態金鑰，處理交換的程式碼（應用或 egress proxy）記憶體中仍持有 OIDC JWT 與外部服務回傳的暫時憑證，可能因意外記錄、SSRF／redirect 重放、供應鏈或 prompt injection 外洩。

**How** 以 capability binding 讓簽章、token 交換與快取都在 Worker isolate 之外完成，Worker 只拿到受限的 fetch()；呼叫前先驗證目的地（僅限 HTTPS、無自訂埠與 userinfo、須在供應商 allowlist），並設 redirect: manual、剝除呼叫端的 Authorization 與 x-api-key 等標頭，再由 runtime 簽章轉發。

**What** Cloudflare Workers 開放測試兩種新 binding：federated_credentials 支援 AWS（自動 SigV4 簽章）、Google Cloud、Anthropic、OpenAI；oidc_tokens 則以 getToken() 回傳原始 OIDC JWT，適用自訂供應商，建議放在獨立 gateway Worker 並透過 Service binding 呼叫。文中 JWT 有效期為五分鐘，原文後段被截斷。

### 重點
- federated_credentials 支援 AWS、Google Cloud、Anthropic、OpenAI；Worker 不需儲存長效 API 金鑰，也不會持有 OIDC JWT 或供應商憑證
- 安全機制：呼叫前驗證目的地並限 HTTPS、redirect: manual、剝除呼叫端的認證標頭與 query 簽章，避免 302 導致憑證被重放至攻擊者網域
- oidc_tokens 會把原始 JWT 放入 Worker 記憶體，應隔離在獨立 gateway Worker（workersDev: false）經 Service binding 使用；Entra ID 需設 alg: RS256，預設為 ES256

**原文：** [cloudflare-blog](https://blog.cloudflare.com/oidc-workers-bindings/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Static API tokens are a liability: if one leaks, it stays valid until you notice and revoke it. OpenID Connect (OIDC) workload identity narrows that window by replacing static keys with short-lived tokens. But OIDC still leaves two secrets in your application's hands — the OIDC token your platform signs, and the short-lived credential the external service returns. If either token leaks, an attacker may be able to use it before it expires. This is the same boundary problem that teams building AI agents and sandboxes are grappling with right now. To keep secrets out of untrusted code, the industry has converged on credential-injecting egress proxies — keeping API keys outside the sandbox and injecting them only on outbound requests to allowlisted hosts. That keeps keys out of the sandbox, but most egress proxies still hold long-lived static keys (or raw OIDC tokens) in memory. We looked at both problems and asked: how can we enforce that boundary directly in the Cloudflare Workers runtime? How can we keep both the OIDC token and the short-lived provider credential completely out of your Worker's reach, to prevent vulnerabilities? The answer, on Cloudflare, is capability bindings . Capability bindings already eliminate credential leaks for Cloudflare services — when you bind a Worker to a KV namespace or D1 database, your Worker never sees an API key, and you cannot leak an API key if there is no API key. But until now, that guarantee stopped the moment your Worker talked to an external cloud or inference provider. And so today we’re making two new bindings available in the Cloudflare Workers runtime , in open beta: Federated credential bindings ( federated_credentials ) extend capability bindings across cloud boundaries by exposing a scoped fetch() API, with built-in support for AWS, Google Cloud, Anthropic, and OpenAI today, and more providers coming soon. OIDC token bindings ( oidc_tokens ) return a raw signed OIDC JWT via getToken() for custom providers and internal APIs. Your code calls fetch(). The Workers runtime handles auth With federated_credentials , you get the security guarantees of a credential-injecting egress proxy directly in your Worker — with no sidecar container, no certificate authority to manage, and zero static keys. Here is what it looks like in practice. For example, to connect a Worker to AWS, start by declaring a federated_credentials binding on your Worker and deploying it: // cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
 worker: {
 name: "orders-worker",
 entrypoint,
 compatibilityDate: "2026-12-07",
 env: {
 ORDERS_AWS: bindings.federatedCredential({
 provider: "aws",
 roleArn: "arn:aws:iam::123456789012:role/orders-worker",
 region: "eu-west-1",
 }),
 },
 },
}); Cloudflare assigns your Worker a permanent on its first deploy (retrievable with cf workers get or the Cloudflare API). That ID stays the same if you rename the Worker, and changes if you delete and recreate it — so deleting and recreating a Worker with the same name can never hijack an existing role. Next, register the Cloudflare /federated issuer as an IAM OIDC identity provider in AWS and pin your IAM role trust policy to that Worker's subject: {
 "Version": "2012-10-17",
 "Statement": [
 {
 "Effect": "Allow",
 "Principal": {
 "Federated": "arn:aws:iam::123456789012:oidc-provider/oidc.cloudflare.com/accounts/ /federated"
 },
 "Action": "sts:AssumeRoleWithWebIdentity",
 "Condition": {
 "Bool": { "sts:RoleAuthorizedByIdp": "true" },

 "StringEquals": {
 "oidc.cloudflare.com/accounts/ /federated:aud": "sts.amazonaws.com",
 "oidc.cloudflare.com/accounts/ /federated:sub": "worker: "
 }
 }
 }
 ]
} And with that, your Worker gets a fetch() API that signs requests with AWS SigV4 automatically: export default {
 async fetch(_request: Request, env: Env): Promise {
 const s3Response = await env.ORDERS_AWS.fetch("https://orders-bucket.s3.eu-west-1.amazonaws.com/latest.json");

 return Response.json({ s3Status: s3Response.status });
 },
} satisfies ExportedHandler ; The same pattern above works for inference providers like Anthropic and OpenAI, meaning you no longer have to store long-lived API keys as secrets: import Anthropic from "@anthropic-ai/sdk";

export default {
 async fetch(_request: Request, env: Env): Promise {
 const anthropic = new Anthropic({
 // The binding strips the placeholder value before forwarding.
 apiKey: "oidc-managed",
 fetch: (url, init) => env.ANTHROPIC.fetch(url, init),
 });

 const message = await anthropic.messages.create({
 model: "claude-sonnet-5-5",
 max_tokens: 256,
 messages: [{ role: "user", content: "Summarize today's order volume." }],
 });

 return Response.json(message);
 },
} satisfies ExportedHandler ; Why both egress proxies and standard OIDC still leave secrets at risk When engineering teams move away from static keys inside application code or agent sandboxes, they usually land on one of two approaches: a credential-injecting egress proxy holding static keys, or standard OIDC workload identity inside their application or proxy. Both are steps forward, but both leave sensitive credentials in userland memory: With standard OIDC, the code that handles the exchange holds two secrets in memory, whether it runs in your app or in an egress proxy: The signed OIDC JWT returned by the identity provider (IdP) The temporary credential returned by the external provider (e.g., OpenAI or Google Cloud) Even a short-lived credential can leak. Here are three ways that can happen in your application or egress proxy: Accidental logging : Debug logs, error traces, or observability pipelines capture an Authorization header or token payload. SSRF and redirect replay : An application or proxy is tricked into following a 302 redirect or mismatching a host allowlist, forwarding a live credential to an attacker-controlled domain. Supply chain and prompt-injection exfiltration : A compromised npm package, malicious MCP tool, or injected instruction reads the credential out of memory and sends it elsewhere. On top of these security risks, everyone ends up reimplementing the same plumbing: fetching a JWT, posting to a provider token endpoint, caching credentials with a refresh margin, and handling retries. You’re forced to either use heavyweight SDKs that abstract this away, or implement it yourself. How federated_credentials keeps tokens out of your Worker’s memory Your Worker’s isolate never shares memory with the code that signs OIDC JWTs or exchanges provider credentials. Cloudflare handles OIDC signing, token exchange, caching, and request authentication outside your Worker's execution context. The only thing your application receives is an env. .fetch(request) binding — which it can only use to call the configured provider (such as Google Cloud, OpenAI, etc.). When your Worker calls the env. .fetch(request) binding, the following steps happen: Validate the destination first. Before signing a token or calling a provider exchange endpoint, the binding rejects non-HTTPS URLs, custom ports, URL userinfo, and any host outside the provider's allowlist. Sign and exchange on a cache miss. If no fresh credential exists in the OIDC binding isolate's in-memory cache, Cloudflare signs a fresh five-minute OIDC JWT and exchanges it with the provider's token endpoint. Strip caller credentials and block redirects. The binding sets redirect: "manual" on every request. It strips Authorization and provider-specific headers such as X-Amz-Security-Token for AWS and x-api-key for Anthropic. It also removes signatures and tokens from the query string. An upstream 302 response can never trick the runtime into replaying an authorization header against an attacker's domain. Authenticate and forward the request. For AWS, the binding signs the request with AWS Signature Version 4 (SigV4) using the temporary STS credentials and sets Authorization , X-Amz-Date , and X-Amz-Security-Token . For Google APIs, Anthropic, and OpenAI, it puts the access token in the Authorization header. For Cloud Run, it puts the Google-signed ID token in X-Serverless-Authorization . The runtime sends the request and returns the Response to your Worker, without the OIDC JWT or the provider credential ever entering your Worker's memory. Each signed JWT identifies the Cloudflare account and the specific Worker making the request. For example: {
 "iss": "https://oidc.cloudflare.com/accounts/ /federated",
 "sub": "worker: ",
 "aud": "sts.amazonaws.com",
 "https://aws.amazon.com/roles": ["arn:aws:iam::123456789012:role/orders-worker"],
 "https://aws.amazon.com/role_session_name": "worker- ",
 "https://aws.amazon.com/session_duration": 900,
 "iat": 1796500000,
 "exp": 1796500300,
 "jti": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d"
} Build your own binding to any provider, using oidc_tokens and Workers RPC Today, federated_credentials supports AWS, Google Cloud, Anthropic, and OpenAI. What if you need to call another provider, or an internal API? What if you’re building your own egress proxy for sandboxes and untrusted code? We’ve built a separate binding for this — oidc_tokens . Rather than fetch() , oidc_tokens provides a getToken() method, which signs and returns a fresh JWT. Because getToken() puts a raw JWT in Worker memory, you should avoid adding oidc_tokens bindings to every application Worker. Instead, create a separate Worker with the oidc_tokens binding, and have other Workers call it via a Service binding . From the perspective of your application Workers, you get the same non-extractable security boundary as a federated_credentials binding, for any provider. Only your gateway Worker handles the JWT and the access token. For example, let’s say your teams need to read invoice JSON files from Azure Blob Storage without storing Azure client secrets or exposing tokens to calling Workers. First, configure the gateway Worker: // cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
 worker: {
 name: "azure-storage-gateway",
 entrypoint,
 compatibilityDate: "2026-12-07",
 workersDev: false,
 env: {
 AZURE_TENANT_ID: bindings.text("00000000-0000-0000-0000-000000000000"),
 AZURE_CLIENT_ID: bindings.text("11111111-1111-1111-1111-111111111111"),
 AZURE_STORAGE_ACCOUNT: bindings.text("acmeinvoices"),
 AZURE_OIDC: bindings.oidcToken({
 audience: "api://AzureADTokenExchange",
 alg: "RS256",
 }),
 },
 },
}); Note two settings in that config: alg: "RS256" (because Microsoft Entra ID requires RSA signatures, whereas oidc_tokens defaults to ES256 ) and workersDev: false (so the gateway has no public URL and can only be reached by Workers in your account via a Service binding). When you deploy this Worker with cf deploy (or wrangler deploy ), the CLI prints its issuer ( https://oidc.cloudflare.com/accounts/ ) and subject ( worker: ). Register those values in a federated identity credential on your Microsoft Entra ID app registration, and grant that app read access to your storage container. Next, write the gateway Worker: // src/index.ts
interface CachedToken {
 accessToken: string;
 fetchedAtMs: number;
 refreshAtMs: number;
}

let cachedToken: CachedToken | undefined;

async function getAzureStorageToken(env: Env): Promise {
 const now = Date.now();
 if (cachedToken && now {
 const url = new URL(request.url);
 const allowedHost = `${env.AZURE_STORAGE_ACCOUNT}.blob.core.windows.net`;

 if (
 url.protocol !== "https:" ||
 url.hostname !== allowedHost ||
 url.port !== "" ||
 url.username !== "" ||
 url.password !== ""
 ) {
 return new Response("Destination host not allowed", { status: 403 });
 }

 const accessToken = await getAzureStorageToken(env);
 const headers = new Headers(request.headers);
 headers.set("Authorization", `Bearer ${accessToken}`);
 headers.set("x-ms-version", "2024-11-04");


[... truncated for safety ...]

</details>
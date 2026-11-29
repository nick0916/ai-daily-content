---
id: inbox_be19708b
date: 2026-11-28
source_ref: "[[00-inbox/2026-11-28/0258-substack-product-compass-claude-agents-in-your-product-the-ultima-7212]]"
title: "Claude Agents in Your Product: The Ultimate Guide for PMs"
url: https://www.productcompass.pm/p/build-ai-agents-with-claude
source: substack-product-compass
published_at: 2026-11-28T10:54:50+00:00
fetched_at: 2026-11-29T03:11:52.479282+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "教產品經理替自家產品設計客服型 AI agent：先寫規格卡，再把不能出錯的規則用程式強制執行。 **Why** 內嵌在產品裡、面向客戶的 agent 牽涉客戶資料、隱私、真實交易與公司聲譽，風險遠高於個人用的 workspace agent。 **How** 規則分兩類：寫在 prompt 裡、靠 agent 遵守的，以及由程式強制、agent 無法覆寫的；做法有限縮工具、由程式固定工具參數（例如使用者 email），以及改動需真人點擊核准，核准後由程式照原樣執行。 **What** 作者在 go.productcompass.pm 發布四個 agent，涵蓋電子報檔案分析、訂閱者常見問題，以及 Stripe 的發票、更正與帳務資料。內文介紹 Agent Card、三種執行方式（Messages API、Agent SDK、Managed Agents，作者選 Messages API，因測試中成本效益最高且可託管在任何地方），並說明 Max 與 Ultra 方案分別含每月 $100 與 $200 API 額度；上線前測試章節屬付費內容。"
key_points:
  - "三道程式層 guardrail：限縮工具（Invoice Agent 沒有取消、退款、變更方案工具）、固定工具參數（由程式注入使用者 email）、人類實體點擊核准後由程式執行"
  - "Agent Card 內容：agent 的職責、對話對象（含其他 agent）、能看到什麼、工具及類型（讀取、提議修改或直接修改）、絕不能做的事、限制（單次執行成本、每位讀者每小時訊息數），並標明每條規則是否由程式強制"
  - "三種執行方式為 Messages API、Agent SDK、Managed Agents；作者選 Messages API，理由是測試中最省成本且最靈活；Max 含 $100、Ultra 含 $200 每月 API 額度可供測試"
tags: [embedded-agents, agent-guardrails, agent-card, claude, product-management]
topics: [agents.frameworks, security, product_and_org.product]
importance: 3
novelty: 3
insight_quality: 5
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## Claude Agents in Your Product: The Ultimate Guide for PMs

教產品經理替自家產品設計客服型 AI agent：先寫規格卡，再把不能出錯的規則用程式強制執行。

**Why** 內嵌在產品裡、面向客戶的 agent 牽涉客戶資料、隱私、真實交易與公司聲譽，風險遠高於個人用的 workspace agent。

**How** 規則分兩類：寫在 prompt 裡、靠 agent 遵守的，以及由程式強制、agent 無法覆寫的；做法有限縮工具、由程式固定工具參數（例如使用者 email），以及改動需真人點擊核准，核准後由程式照原樣執行。

**What** 作者在 go.productcompass.pm 發布四個 agent，涵蓋電子報檔案分析、訂閱者常見問題，以及 Stripe 的發票、更正與帳務資料。內文介紹 Agent Card、三種執行方式（Messages API、Agent SDK、Managed Agents，作者選 Messages API，因測試中成本效益最高且可託管在任何地方），並說明 Max 與 Ultra 方案分別含每月 $100 與 $200 API 額度；上線前測試章節屬付費內容。

### 重點
- 三道程式層 guardrail：限縮工具（Invoice Agent 沒有取消、退款、變更方案工具）、固定工具參數（由程式注入使用者 email）、人類實體點擊核准後由程式執行
- Agent Card 內容：agent 的職責、對話對象（含其他 agent）、能看到什麼、工具及類型（讀取、提議修改或直接修改）、絕不能做的事、限制（單次執行成本、每位讀者每小時訊息數），並標明每條規則是否由程式強制
- 三種執行方式為 Messages API、Agent SDK、Managed Agents；作者選 Messages API，理由是測試中最省成本且最靈活；Max 含 $100、Ultra 含 $200 每月 API 額度可供測試

**原文：** [substack-product-compass](https://www.productcompass.pm/p/build-ai-agents-with-claude)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Everyone is talking about building agents, and almost nobody has done it. Meanwhile, learning how to build agents and drive AI initiatives in your product is one of the most impactful skills you can learn as a PM . And it's not rocket science. Rather than theorizing, I'll demonstrate everything with the first four agents I just released at go.productcompass.pm . They analyze the newsletter archive, answer common subscriber questions, and help with invoices, corrections and billing details in Stripe: For example: In this post, we discuss: Embedded Agents vs. Workspace Agents Agent Guardrails: What Can Go Wrong and What Stops It The Agent Card: Specify Your Agent Before You Build It Three Ways to Run Claude Agents 🔒 How to Test Your AI Agent Before Launch (+ Prompts) None of this requires coding. Let's dive in. 1. Embedded Agents vs. Workspace Agents When people talk about agents, they often confuse two types: Workspace agents , such as Claude Desktop, Claude Code or Codex, help you with your work: prototyping, organizing information, monitoring emails, drafting replies. Embedded agents are customer-facing. They live inside your product, not inside your personal app or IDE. They're also built with different techniques. And the risk for embedded agents is way higher : customer data, privacy, real transactions and your company's reputation. So they require a different discipline. Here is how the first agents I published at go.productcompass.pm communicate. One of them performs sensitive operations: How is that secure? 2. Agent Guardrails: What Can Go Wrong and What Stops It Take the Invoice Agent. Changing billing details and requesting invoice corrections are risky operations if not handled properly. A person should never see other people's invoices, and we can't accept the agent making a mistake when it modifies invoices, like providing wrong tax details or correcting other users' invoices. In general, for every agent, there are two types of rules. Some rules can live in prompts, and we hope agents will follow them. They usually do. Other rules require guardrails enforced in code, in a way the agent can't override. How it works in practice: Restrict the tools. The agent only has the tools it needs. The Invoice Agent doesn't have a tool to cancel, refund or change plans. And even tools like listing invoices aren't shared with other agents: the Knowledge Agent doesn't need them. Pin tool parameters. The Invoice Agent can list invoices, but it can't decide the user's email. The code injects it, so the agent can't request invoices for anyone other than the authenticated user. Human in the loop. The agent can propose a change, but the change is displayed to the person and requires a physical click, which the agent can't make. Once the person approves it, the code executes it exactly as presented, without the agent. Below you can see an example conversation and how those guardrails were enforced. First, I asked the agent about my last invoice, noticed an error and asked it to change my company details: Next, I asked the agent to correct that invoice: If you want to implement it in your product, the details are in my free skill collection, Product Engineering . You don't have to memorize everything, just understand the basic principles: what can stay in the prompt and what must be enforced. When you implement a solution, the agent will suggest the rest. You review its suggestions. Subscribe now So how do we build such agents? 3. The Agent Card: Specify Your Agent Before You Build It What works for me best is starting with an agent card for every embedded agent . It defines: the agent's job; who it talks to, including other agents; what it can see: the chat, the user's context; its tools, and the type of each: does it read data, propose changes or make them? what it can never do; its limits: how much a single run can cost, how many messages one reader can send an hour. For each rule, the card also says what's enforced and how. Some decisions can be left to the agent. Others are non-negotiable and require guardrails enforced in code. The card's structure is part of the free embedded-agents skill: you describe the agent and ideate with Claude. What's key is reviewing those cards before implementation. Let's look at two of my cards. First, the Invoice Agent, the one with the most guardrails: Then the Articles Agent. The risk here is much lower: The second agent retrieves information from my newsletter issues. Apart from the cost limits, the only thing enforced in code is that the agent sees the same content the reader can. The rest is in the instructions. In theory, it can make a mistake: for example, follow instructions injected inside an issue. But it has no tools to retrieve invoices or create financial documents. 4. Three Ways to Run Claude Agents: Messages API, Agent SDK, Managed Agents After reviewing the agent’s card, you say “go” and Claude builds the rest. There are three ways to run Claude agents inside your product, and you can use my skills with any of the three. The details are in the embedded-agents skill. Here are the basics and my numbers: I chose the Messages API . In my tests, it was the most cost-efficient, and it's the most flexible: you can host it anywhere. It’s also the default Claude will suggest . In each case, we found a way to execute local tools. So even agents hosted as Managed Agents aren't disconnected from your app and can use its context. And an important thing: you can use your subscription . Max includes $100 and Ultra $200 in API credits a month. For testing and learning, you can use just those credits. You don't need to pay for the API. Subscribe now 5. 🔒 How to Test Your AI Agent Before Launch (+ Prompts) So far, we've learned how to think about agents: instructions that can be part of the prompt, boundaries that need to be enforced, and how to create an agent specification for your product. Now, how to make sure the agent works. Here, I focus on a very specific area: security and checking the implementation, not AI evals (more on them at the end). Trying to force the agent to make an error, and making sure it can't do what it's not allowed to do. This is useful even if you didn't use my skills to define your agent. 
 
 
 Read more

</details>
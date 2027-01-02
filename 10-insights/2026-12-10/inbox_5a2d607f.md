---
id: inbox_5a2d607f
date: 2026-12-10
source_ref: "[[00-inbox/2026-12-10/0330-uber-engineering-from-prompt-to-solution-the-platform-beh-52a6]]"
title: "From Prompt to Solution: The Platform Behind 30,000 AI-Built Apps at Uber"
url: https://www.uber.com/us/en/blog/ai-vibe-coding/
source: uber-engineering
published_at: 2026-12-10T00:00:00+00:00
fetched_at: 2027-01-02T03:34:06.117100+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "給員工一個平台，只要對 AI 代理說出需求，就能做出能查資料、能跟同事共用的內部應用，並自動處理權限與驗證。 **Why** 代理能在幾分鐘內寫出有介面的應用，但要真正解決商業問題，需要儲存資料的地方以及員工日常使用工具的存取權；作者的主要心得是「讓每個人都能用到所有工具，人就會在 AI 上發揮」。 **How** Vibe 是建立在 MCP server 與一組 agent skills 上的應用平台，透過 Uber 的 MCP Gateway 連接資料查詢、Slack、Google Docs 等；呼叫會帶上實際使用者身分，由後端服務套用自己的權限，應用本身不持有公司資料憑證。代理發佈前會先推到 staging slot，以 headless 瀏覽器做端對端測試；刪除或轉移應用只能由代理提出請求，需人類在 30 分鐘內按下確認鈕才執行。 **What** 標題指出平台承載 30,000 個 AI 打造的應用，全部為 Uber 內部工具，在員工身分系統後執行。應用與檔案存於 Terrablob，有自製版本控管與每個應用 11 個 staging slot，也可同步 git repo；內部調查估計省下數千週工程與協調時間，例如補貨預測應用可提前至少 180 天預警缺貨，合作夥伴認證應用估計每月為支援團隊省約 100 小時。由於平台由端到端掌控，才能快速做大型遷移，包含 15,000 個應用一天內搬遷與資料庫遷移，但後半段內容已被截斷，細節無法在此確認。"
key_points:
  - "權限設計：應用不持有公司資料憑證，所有呼叫經 MCP Gateway 並帶使用者身分，後端服務套用該人自己的權限，沒有驗證身分的呼叫一律拒絕；應用預設私有"
  - "安全護欄：代理要刪除或轉移應用只能「提出請求」，系統發私訊含 Confirm/Cancel 按鈕，30 分鐘內由人類確認才執行；support bot 以提問者權限運作且一律無法執行管理類動作"
  - "可靠性：發佈前先推 staging slot 並以 headless 瀏覽器端對端驗證，每個應用有 11 個 slot 與版本還原；技能隨模型進步變得更小、更偏向指向工具與範例，原本擔心 66 個工具會讓代理混亂，現在已不成問題"
tags: [vibe-coding, internal-platform, mcp-gateway, agent-skills, uber, enterprise-ai-adoption]
topics: [agents.mcp, product_and_org.adoption, security]
importance: 4
novelty: 4
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## From Prompt to Solution: The Platform Behind 30,000 AI-Built Apps at Uber

給員工一個平台，只要對 AI 代理說出需求，就能做出能查資料、能跟同事共用的內部應用，並自動處理權限與驗證。

**Why** 代理能在幾分鐘內寫出有介面的應用，但要真正解決商業問題，需要儲存資料的地方以及員工日常使用工具的存取權；作者的主要心得是「讓每個人都能用到所有工具，人就會在 AI 上發揮」。

**How** Vibe 是建立在 MCP server 與一組 agent skills 上的應用平台，透過 Uber 的 MCP Gateway 連接資料查詢、Slack、Google Docs 等；呼叫會帶上實際使用者身分，由後端服務套用自己的權限，應用本身不持有公司資料憑證。代理發佈前會先推到 staging slot，以 headless 瀏覽器做端對端測試；刪除或轉移應用只能由代理提出請求，需人類在 30 分鐘內按下確認鈕才執行。

**What** 標題指出平台承載 30,000 個 AI 打造的應用，全部為 Uber 內部工具，在員工身分系統後執行。應用與檔案存於 Terrablob，有自製版本控管與每個應用 11 個 staging slot，也可同步 git repo；內部調查估計省下數千週工程與協調時間，例如補貨預測應用可提前至少 180 天預警缺貨，合作夥伴認證應用估計每月為支援團隊省約 100 小時。由於平台由端到端掌控，才能快速做大型遷移，包含 15,000 個應用一天內搬遷與資料庫遷移，但後半段內容已被截斷，細節無法在此確認。

### 重點
- 權限設計：應用不持有公司資料憑證，所有呼叫經 MCP Gateway 並帶使用者身分，後端服務套用該人自己的權限，沒有驗證身分的呼叫一律拒絕；應用預設私有
- 安全護欄：代理要刪除或轉移應用只能「提出請求」，系統發私訊含 Confirm/Cancel 按鈕，30 分鐘內由人類確認才執行；support bot 以提問者權限運作且一律無法執行管理類動作
- 可靠性：發佈前先推 staging slot 並以 headless 瀏覽器端對端驗證，每個應用有 11 個 slot 與版本還原；技能隨模型進步變得更小、更偏向指向工具與範例，原本擔心 66 個工具會讓代理混亂，現在已不成問題

**原文：** [uber-engineering](https://www.uber.com/us/en/blog/ai-vibe-coding/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

From Prompt to Solution: The Platform Behind 30,000 AI-Built Apps at Uber

Vibe at Uber

Conclusion

Impact

How Vibe Works

How People Use the Apps

What People Built

Guardrails

Being Responsive to Requests

The Advantage of Full-Stack Control

What's Next?

Acknowledgments

Development

Code and App Storage

From Live Queries to Scheduled Refreshes

The Vibe Console

Identity

Permissions

Confirmed Actions

How to Run a Support Bot

15,000 Apps Moved in a Day

A DB Migration in Days, Not Months

Sr Staff Engineer

AI agents are improving rapidly but need tools to enable everyone at Uber to turn AI into more than simply text and instead build applications. Agents are now at a point where we can give them a platform to build real solutions for a myriad of business problems. They can write the code for an app in minutes if it has a UI, a place to store data, and access to all the tools employees use to solve their problems today.

Vibe is Uber's platform for internal apps and agentic workflows that employees build with AI agents. An employee prompts what they want, pastes in screenshots and other context, and the agent can plan, build, verify, and deploy. The platform handles auth, permissions, building, testing, and sharing with coworkers. Vibe is an internal tool today: every app runs behind Uber's employee identity system, and none of what's described here touches user-facing products.

Figure 1: What Vibe apps use, sized by the number of apps that use each.

We tried to estimate how much Vibe was helping, in terms of what it unlocked, the time it saved, and the time avoided from coordination. Most app builders are outside of engineering. Based on owner surveys, Vibe apps saved thousands of weeks of engineering and coordination time across the company. One supply team's app draws on more database tables than a spreadsheet could handle. It tracks how fast each warehouse uses its stock of devices and forecasts shortages at least 180 days ahead, which the team needs because purchase orders and product lead times are long. The team had no such tool before. Another app certifies a partner's integration with our delivery products: it runs queries and checks the results against that product's rules. A support team used to do each certification by hand from a ticket queue. Now account managers run it themselves and tell the partner the result almost instantly, and the owner estimates that it saves the support team about 100 hours a month.

Figure 2: People who have built a Vibe app, and people who have used one. This post is for companies that want their employees to build internal apps with AI agents. Our main lesson is that giving everyone access to tools lets them flourish with AI. We share how Vibe gives people all the internal tools we have through the MCP (Model Context Protocol) Gateway, how we built it safely for enterprise privacy and security, how we made it work with all kinds of agents, and how we stay responsive to requests.

Vibe is an app platform built on an MCP server and a set of agent skills. Vibe was built to be AI-native so everything can be done from the MCP tools. It acts as a connector and router for access to APIs, tools, and other services: data queries, Slack®, Google DocsTM, and all the other MCP servers at Uber. The Vibe MCP works as the web server, the MCP router, the skill host, the test harness, the observability system, access control, and host for utility tools. It has special skills for building, such as database persistence and schema, frontend code, and access controls. Any agent that can load skills and call MCP tools can build an app, so Vibe works from all our agents.

Figure 3: How Vibe builds, serves, and runs an app, and the MCP tools with the most calls. The skills transform a prompt and idea to a spec through to a working app. As models and agents have gotten better these skills have gotten smaller and more focus on pointing agents to tools that have context and existing examples. Most agents can be pointed to the Vibe mcp, some context and can build. We also used to worry about vibe having 66 tools and agents getting confused. Now agents know how to work around and figure out which to use when.

Figure 4: How an agent builds and checks a Vibe app. Before an agent publishes, it pushes the new version to a staging slot and runs full end-to-end tests using a headless browser. It checks what is loaded, clicks and uses buttons, and brings up any problems it finds. Users keep an updated spec.md on what the app does and what to check.

Figure 5: How an agent verifies a Vibe app before it publishes. Apps share a set of ready-made components, such as a sortable table, a chart, and a metric card. We have style guides and ideas so apps have some common visual styles or can go in many directions. There are utilities for setting up custom observability, alerts, custom access control per person or group, and performance improvements. An app can count page views, clicks, and custom events.

All Vibe changes are triaged, implemented, reviewed and verified by agents. We keep an updated agents.md , verification skills, sets of apps to verify, and staging slots to end-to-end verify all changes. When verifying a new change it’s deployed to a staging environment and agents test all the tools and use headless browsers to verify the expected change and watch for regressions. A support agent also watches for error logs and metrics to report and fix whatever comes up.

Everything about an app exists as files in Terrablob, our blob store. Each app has a meta.json with its settings, such as its owner, name, and visibility, and a head.json that points to the live version and the staging slots.

Vibe handles version control by building its own versioning. Users can push to staging, roll back, and compare different versions. To undo a bad change, the agent restores an older version, which Vibe publishes again as a new one. Each app also has 11 staging slots, each with its own URL and test data, so several people can try different changes to one app, to smoke test and play around before publishing. People can also sync an app with a git repo, so several teammates can work on the same app at the same time without overwriting each other. Everyone can merge there without reviews, because any publish can be restored. When an app needs stricter control, its owner graduates it, and from then on production changes only through a release built from the main branch in git.

Figure 6: How Vibe keeps an app's versions, and the graduation path to git.

Uber has an amazing data platform and everyone at Uber makes data-driven decisions, so it's no surprise many apps needed custom queries and pipelines. The first apps would trigger queries on page load to the query MCP. The queries would time out, so we created a caching primitive, updated the skills, and everyone's apps switched over. It still made the first load slow, and more and more queries were being run, so we set up a way for agents to query ahead of time. We made Vibe data pipelines using Apache Airflow® jobs. Users ask for scheduled refreshes and the agent handles everything. It figures out the SQL, where to put the pipeline, efficient joins, and where to store the data accessible to the app. We set up a separate support channel and agent for help building these pipelines.

Vibe was built to be AI-native and run entirely from the agent. We found that sometimes we still wanted a nice UI to sanity check what's going on and explore as we made more apps and added more features. We made the Vibe Console, which lets people manage their apps, look at metrics, find other similar apps, see what's popular, and do admin actions. These use all the same tools that agents do, just from the browser.

The first Vibe apps were dashboards, trackers, and more dynamic spreadsheets. People came up with knowledge bases, dynamic workflows of formerly arduous runbooks and processes, training games, and apps that send agents to write code and open pull requests.

Figure 7: Vibe apps built and used. Figure 8: Apps that 3 or more people used, and people who used an app again the next week. Some apps are written for human and/or agent use. Because all apps and tools can be used by agents, some users build apps that people can pass to their agent to use and enter info. One product organization moved its yearly planning out of separate spreadsheets and into a flow that links each incoming request to a problem, a solution, KPIs, and a priority. Some product managers have their own agent add their proposals and their requests for other teams' time, and the app shows in real time what the engineering teams have capacity to fund.

Figure 9: Apps that employees built on Vibe.

Vibe lets employees build with the data and APIs to which they have access. We had to build a platform that enforces and respects the existing access, permissions, privacy, and security settings. It also needed to balance letting people build as fast as they can while keeping some destructive actions behind a human-in-the-loop confirmation. As people depend on Vibe apps, we also needed a way to graduate apps to a higher level of verification.

The services that hold company data already decide who may see what, and we didn't want a second set of permissions for AI. So a Vibe app holds no credential for company data. When an app or an agent calls an internal service, the call goes through Uber's MCP Gateway with the identity of the person using the app, and the service applies its own permissions for that person. Vibe refuses a call that carries no verified person. Two people who open the same app each get only what they may see.

Figure 10: Each call reaches the service with the identity of the person using the app. Our own agents get the same access as the person they act for. The support bot acts with the permissions of the person who asked, and Vibe refuses it every admin action.

All apps start as private. Owners and admins for apps can change access levels for people, groups, agents, and services. These can be updated from the MCP or from the Vibe Console.

Figure 11: The permissions an owner can grant in a Vibe app.

We didn't want an agent to delete or transfer an app by accident, so an agent can only ask. The tool that the agent calls only records the request. Vibe then sends a direct message with a Confirm button and a Cancel button, and the action runs only if the person confirms within 30 minutes.

Figure 12: Who decides each action on a Vibe app, and how a delete or a transfer is confirmed.

We treated the support of Vibe users like we were running an internal startup. We did focus groups, opened many feedback channels, and tried to fix as many as we could as fast as we could with a software factory. Every time we fixed a feature, we added a new verification from the original asker.

Figure 13: How we split the work on Vibe with agents. The support bot can be used to help build, navigate how to design your app, and tag us when there's an admin action.

We have an agent that watches Slack questions in our support channel to help users with how to build, problems with the platform, and feature requests. It's effective because it's very close to the same agents people are using to build. What improved effectiveness was including the context of past apps built, root-cause-analysis skills, and the freedom to go and verify things for itself. We have a second agent that regularly runs over the queue and checks past answers. It looks to see if the problem was resolved, if there were tool call failures, and works to improve the setup of the original bot with evals.

Since we have end-to-end control of the stack, we could do big migrations easily. We changed the structure of the files and code and moved all the app collections to a different database. We can make a better experience because we do giant framework changes more often, and we can do them because our agents can

[... truncated for safety ...]

</details>
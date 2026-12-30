---
id: inbox_9df8a273
date: 2026-12-14
source_ref: "[[00-inbox/2026-12-14/1319-substack-lennys-newsletter-how-i-ai-gpt-6-3-astra-review-how-metavi-3010]]"
title: "🎙️ How I AI: GPT-6.3 Astra review + How Metaview hit 90% AI adoption company-wide"
url: https://www.lennysnewsletter.com/p/how-i-ai-gpt-63-astra-review-how
source: substack-lennys-newsletter
published_at: 2026-12-14T16:01:57+00:00
fetched_at: 2026-12-29T13:42:04.585654+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "兩集實測：讓 AI 整夜自己清理程式碼債，以及一家公司如何把 AI 使用率推到近九成。 **Why** Claire 對 GPT-6.2 最大的不滿是它太早放棄；Metaview 則想知道誰真的在用 AI，而不只是誰有授權。 **How** Codex Persistent Mode 給 Codex 數小時到整夜的時間跨度，搭配 GPT-6.3 Astra 更高的 token 效率；Metaview 依人、部門、產品、工具追蹤使用量。 **What** Claire 用 70 個 subagent 一夜刪除 11.7 萬行、新增 6.4 萬行、保持 8,000 個測試通過，跨 ChatPRD、cxo.dev、JibJob 共移除近 25 萬行。她認為 Astra 是出色的工程師、較弱的產品策略家，簡單任務要關掉 Persistent Mode。Metaview 週使用率從不到 20% 升到 88%，內部 Slack 程式 agent Rook 已合併 1,600 多個 PR。"
key_points:
  - "Codex Persistent Mode + GPT-6.3 Astra：70 個 subagent 一夜移除 117,000 行、新增 64,000 行，8,000 個測試持續通過"
  - "Persistent Mode 搭配 computer use 可做約兩小時的預覽環境 QA；簡單任務應關閉以免過度工作"
  - "Metaview 週 AI 使用率達 88%，Rook 在 3,500 個 session 中合併 1,600 多個 PR；原文稱 Opus 5.5 發布後使用量跳升"
tags: [codex-persistent-mode, gpt-6-3-astra, subagents, tech-debt, ai-adoption]
topics: [foundation_models.gpt, agents.coding_agents, product_and_org.adoption]
importance: 3
novelty: 3
insight_quality: 4
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## 🎙️ How I AI: GPT-6.3 Astra review + How Metaview hit 90% AI adoption company-wide

兩集實測：讓 AI 整夜自己清理程式碼債，以及一家公司如何把 AI 使用率推到近九成。

**Why** Claire 對 GPT-6.2 最大的不滿是它太早放棄；Metaview 則想知道誰真的在用 AI，而不只是誰有授權。

**How** Codex Persistent Mode 給 Codex 數小時到整夜的時間跨度，搭配 GPT-6.3 Astra 更高的 token 效率；Metaview 依人、部門、產品、工具追蹤使用量。

**What** Claire 用 70 個 subagent 一夜刪除 11.7 萬行、新增 6.4 萬行、保持 8,000 個測試通過，跨 ChatPRD、cxo.dev、JibJob 共移除近 25 萬行。她認為 Astra 是出色的工程師、較弱的產品策略家，簡單任務要關掉 Persistent Mode。Metaview 週使用率從不到 20% 升到 88%，內部 Slack 程式 agent Rook 已合併 1,600 多個 PR。

### 重點
- Codex Persistent Mode + GPT-6.3 Astra：70 個 subagent 一夜移除 117,000 行、新增 64,000 行，8,000 個測試持續通過
- Persistent Mode 搭配 computer use 可做約兩小時的預覽環境 QA；簡單任務應關閉以免過度工作
- Metaview 週 AI 使用率達 88%，Rook 在 3,500 個 session 中合併 1,600 多個 PR；原文稱 Opus 5.5 發布後使用量跳升

**原文：** [substack-lennys-newsletter](https://www.lennysnewsletter.com/p/how-i-ai-gpt-63-astra-review-how)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

I Hated GPT-6.2. GPT-6.3 Astra Changed My Mind. Listen now on YouTube • Spotify • Apple Podcasts Brought to you by: WorkOS —Make your app enterprise-ready, with SSO, SCIM, RBAC, and more Vanta —Automate compliance and simplify security In this solo episode, Claire puts GPT-6.3 Astra and Codex Persistent Mode through 72 hours of real work, from an overnight code cleanup involving 70 subagents to front-end QA, accounting, stock research, and animated 3D scenes. She shares where Astra opens up new creative possibilities, where it loses the plot, and why she’s back on Codex. Biggest takeaways: Codex Persistent Mode fixes one of GPT-6.2’s most frustrating limitations. Claire’s biggest complaint with GPT-6.2 was that it gave up too early. Persistent Mode gives Codex a multi-hour or overnight time horizon and, paired with GPT-6.3 Astra’s improved token efficiency, lets her hand off much larger problems before bed. AI can now clean up the technical debt created by fast prototyping. Across ChatPRD, cxo.dev, and JibJob, Claire removed nearly 250,000 lines of code, including tests, documentation, libraries, and old UI components. In one overnight run, 70 subagents removed 117,000 lines, added 64,000, centralized duplicated logic, and kept 8,000 tests passing. GPT-6.3 Astra is an exceptional engineer and a poor product strategist. Claire found that its efficiency sometimes came at the expense of complete thinking, especially during long autonomous runs. She trusts Astra to execute a well-defined specification, but not to decide what product should be built. Persistent Mode needs to be turned off for simple tasks, and side chats matter when it stays on. It is useful for reproducing bugs, code review, and frame-by-frame video inspection, but it can wildly overwork a basic request. In long threads, side chats also let Claire ask questions or create skills without losing context to compaction. Persistent Mode combined with computer use creates a powerful QA loop. While reviewing a large ChatPRD cleanup, Claire asked Codex to test the preview environment. It spent nearly two hours working through the app, checking the front end, finding bugs, and verifying that the first pull request was safe to merge. Painterly 3D scenes and animated shorts can now be built largely in code. Claire used Blender Grease Pencil and a custom C++ CPU renderer to push Astra beyond the usual space shooters and race cars. The model still struggles with human anatomy, but once a visual style is encoded into a skill, it can be reused across new ideas. The biggest creative bottleneck is often vocabulary, not intelligence. A few unfamiliar words about a custom CPU renderer produced a dramatically different result from Claire’s usual Blender prompts. Repeated use also exposes Astra’s creative defaults, including “Every...” openings, unexpected octopuses and lighthouses, and oversize capital letters. GPT-6.3 Astra is Claire’s “fun” model and a genuine creative unlock. She still uses Claude Code for certain animations and Gemini with Antigravity for short-form video edits, but Astra helps bridge the gap between the games, films, and software people imagine and what they can actually build. Detailed workflow walkthroughs from this episode: ↳ Automate Front-End QA Testing for a Preview Deployment Using an AI Agent: https://www.chatprd.ai/how-i-ai/workflows/automate-front-end-qa-testing-for-a-preview-deployment-using-an-ai-agent ↳ Create Interactive, Painterly Animations Using AI and Blender: https://www.chatprd.ai/how-i-ai/workflows/create-interactive-painterly-animations-using-ai-and-blender How Metaview Hit 90% AI Adoption Company-Wide | Nick Mayhew Listen now on YouTube • Spotify • Apple Podcasts Brought to you by: WorkOS —Make your app enterprise-ready, with SSO, SCIM, RBAC, and more Auros —The human network behind AI Metaview went from less than 20% to nearly 90% weekly AI adoption in under a year. In this episode, Member of Product Staff Nick Mayhew walks through how the company’s ops and finance teams used Claude Code and an MCP to turn a spreadsheet into a live analytics system, then shows Rook, Metaview’s internal Slack coding agent, which has helped merge more than 1,600 PRs. He also shares what building these systems taught Metaview about hands-on adoption, agent design, and controlling costs. Biggest takeaways: The useful metric is not how many people have an AI license but what they do with it. Nick’s system tracks usage by person, department, product, and tool, revealing patterns a license report would miss. It even showed UK SDRs shipping code. Non-engineers understand more about data than they realize. Metaview’s operations and finance teams built the analytics warehouse with Claude Code despite having no SQL background. People who build financial models already understand clean schemas and sources of truth. Claude Code gives them a new interface for that knowledge. Spreadsheets fail when their hidden context lives with one person. Metaview replaced a master spreadsheet full of undocumented patches and joins with a database connected through an MCP. Now anyone can ask questions and get answers without relying on a single data expert. Better models can create sudden adoption spikes. Metaview’s usage jumped after the release of Opus 5.5 because the agents immediately became more capable. Nick’s lesson is to avoid over-engineering the surrounding system and let model improvements compound the returns on that investment. Building an internal coding agent is also a product education program. Metaview’s Slack agent, Rook, has helped merge more than 1,600 pull requests across 3,500 sessions. The lessons Nick learned in the process now shape the recruiting agents Metaview sells to customers. 2027 may be the year of optimizing agent costs. Nick expects companies to adopt frontier models first, see the bill, and then route simpler tasks to cheaper alternatives. Metaview is already considering who controls model selection and whether employees should be able to cap their own spending. High adoption makes the remaining non-users visible. Metaview has reached 88% weekly AI adoption, and the remaining 12% are mostly people on leave. Tracking usage makes it possible to identify who is getting value and who needs a different kind of support. Agents remove the friction that keeps people from doing what they enjoy. Nick started writing more because Opus 5.5 made the blank page less intimidating, and he played more piano after an AI shopping agent handled the hassle of finding sheet music. Remove the annoying step before an activity, and people do more of it. Detailed workflow walkthroughs from this episode: ↳ Query Your Company’s AI Adoption Data Using a Custom Claude Connector: https://www.chatprd.ai/how-i-ai/workflows/query-your-company-s-ai-adoption-data-using-a-custom-claude-connector ↳ Use a Slack Agent for Automated Meeting Preparation: https://www.chatprd.ai/how-i-ai/workflows/use-a-slack-agent-for-automated-meeting-preparation If you’re enjoying these episodes, reply and let me know what you’d love to learn more about: AI workflows, hiring, growth, product strategy—anything. Catch you next week, Lenny P.S. Want every new episode delivered the moment it drops? Hit “Follow” on your favorite podcast app.

</details>
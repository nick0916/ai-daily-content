---
id: inbox_4f21ccb1
date: 2026-12-17
source_ref: "[[00-inbox/2026-12-17/1318-claude-code-releases-v2-1-352-d790]]"
title: "v2.1.352"
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.352
source: claude-code-releases
published_at: 2026-12-17T18:35:15+00:00
fetched_at: 2026-12-29T13:28:07.037219+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Claude Code v2.1.352 新增堆疊分支一次審查與 MCP 參數級權限規則，並修掉大量 session、認證與沙盒問題。 **What** Claude Code v2.1.352 新增 `/code-review --stack`，可一次審查一個分支及其所堆疊的分支，結果依分支分組；加上 `--comment` 時，每個發現會貼到對應分支的 PR。設定檔現在可對 MCP 工具的單一參數設 deny/ask 規則，例如 `mcp__github__create_pull_request(repo:acme*)`；另新增 `pluginRedirects` 受管設定、`sandbox.network.allowLocalPorts`（macOS）、`OTEL_LOG_TOOL_NAMES`，以及 Opus 5.5 與最新 Fable 在 Google Cloud 上的 `/fast` 模式。修正部分包含 headless/SDK/雲端 session resume 遺失先前對話、`claude -p` 結果只剩最後一段、transcript 因每次 compaction 重複存工具呼叫清單而膨脹數 GB，以及 Claude Desktop 覆蓋 `~/.claude.json` 登入帳號等；內文後段被截斷。"
key_points:
  - "`/code-review --stack` 一次審查堆疊分支，搭配 `--comment` 把發現貼到各分支自己的 PR"
  - "設定檔可對 MCP 工具單一參數設 deny/ask 規則，如 `mcp__github__create_pull_request(repo:acme*)`；新增 `pluginRedirects` 讓組織把使用者導向自管 marketplace 的審核版 plugin"
  - "修正 transcript 因每次 compaction 都存一份全部工具呼叫清單而膨脹數 GB、resume 變慢，以及 Claude Desktop 覆蓋 `~/.claude.json` 登入帳號的問題"
tags: [claude-code, release-notes, code-review, mcp-permissions, sandbox]
topics: [agents.coding_agents, agents.mcp]
importance: 3
novelty: 2
insight_quality: 2
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## v2.1.352

Claude Code v2.1.352 新增堆疊分支一次審查與 MCP 參數級權限規則，並修掉大量 session、認證與沙盒問題。

**What** Claude Code v2.1.352 新增 `/code-review --stack`，可一次審查一個分支及其所堆疊的分支，結果依分支分組；加上 `--comment` 時，每個發現會貼到對應分支的 PR。設定檔現在可對 MCP 工具的單一參數設 deny/ask 規則，例如 `mcp__github__create_pull_request(repo:acme*)`；另新增 `pluginRedirects` 受管設定、`sandbox.network.allowLocalPorts`（macOS）、`OTEL_LOG_TOOL_NAMES`，以及 Opus 5.5 與最新 Fable 在 Google Cloud 上的 `/fast` 模式。修正部分包含 headless/SDK/雲端 session resume 遺失先前對話、`claude -p` 結果只剩最後一段、transcript 因每次 compaction 重複存工具呼叫清單而膨脹數 GB，以及 Claude Desktop 覆蓋 `~/.claude.json` 登入帳號等；內文後段被截斷。

### 重點
- `/code-review --stack` 一次審查堆疊分支，搭配 `--comment` 把發現貼到各分支自己的 PR
- 設定檔可對 MCP 工具單一參數設 deny/ask 規則，如 `mcp__github__create_pull_request(repo:acme*)`；新增 `pluginRedirects` 讓組織把使用者導向自管 marketplace 的審核版 plugin
- 修正 transcript 因每次 compaction 都存一份全部工具呼叫清單而膨脹數 GB、resume 變慢，以及 Claude Desktop 覆蓋 `~/.claude.json` 登入帳號的問題

**原文：** [claude-code-releases](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

What's changed 
 
 Added /code-review --stack to review a branch and those it is stacked on in one run, with findings grouped by branch. With --comment , each finding goes to its own branch's pull request 
 Added support in settings files for deny and ask rules on one parameter of an MCP tool, such as mcp__github__create_pull_request(repo:acme*) 
 Added pluginRedirects managed setting: organizations can move users from a plugin to a vetted copy in a marketplace they manage, keeping its enabled state and non-secret options 
 Added tabs to /diff for your session's repositories, such as one added with /add-dir , and /diff support for sessions started in a folder that holds several repositories 
 Added sandbox.network.allowLocalPorts to let sandboxed commands on macOS connect to specific localhost ports 
 Added fast mode ( /fast ) on Claude Models on Google Cloud (Anthropic managed), except in Claude Desktop, for Opus 5.5 and the newest Fable; it falls back to standard speed if refused 
 Added OTEL_LOG_TOOL_NAMES to log MCP, skill and plugin names, without tool inputs, in OpenTelemetry's tool, skill_activated and plugin_loaded events 
 Added Rust to the /claude-api skill: in Rust projects, Claude now uses the Anthropic SDK for Rust instead of suggesting cURL 
 Added a warning at startup when CLAUDE_CONFIG_DIR starts with ~ : it isn't expanded, so each project gets its own config folder 
 Added warnings to /doctor and claude doctor when macOS's file-watching service uses too much memory or your shell is slow to start even without its startup files 
 Fixed Claude in Chrome replacing a page you were filling in more often than before when you asked for another website after /compact (regression in 2.1.349) 
 Fixed git commands asking every time below a home folder that is a git repository: the prompt now names a command that lets you trust that repository and end the questions (regression in 2.1.349) 
 Fixed builtin: not found lines in Bash output when CLAUDE_CODE_SHELL is a wrapper script that starts a plain sh (regression in 2.1.348) 
 Fixed Bash commands that set a shell variable, such as X=1; ls , briefly asking for permission (or being refused with -p ) early in a session (regression in 2.1.333) 
 Fixed npm updates replacing a working Claude Code with one that doesn't start when the download was cut off 
 Fixed headless, SDK and cloud sessions losing their earlier conversation on resume, for example after an empty message or a background job's report 
 Fixed a message being lost when you sent it after /clear while Claude was working 
 Fixed Claude being told that a command or edit was rejected when you pressed Esc after it had started, which could make it do the work twice 
 Fixed workflow agents starting over from the beginning after a usage limit reset, or when you resumed the workflow; they can now continue from where they stopped 
 Fixed claude -p results holding only the last part of Claude's answer, or nothing when the reply ends in thinking ( #117290 , #117229 ) 
 Fixed removing a worktree deleting the files of a disk or folder mounted inside it (Linux and WSL) 
 Fixed claude purge deleting the sessions of another project with a similar path, such as my_app when purging my-app ; any memory that the two share is still deleted 
 Fixed moving a session to the background, with ← , /background or the exit dialog, losing a conversation that was never saved to disk; the session now stays open and says why 
 Fixed a background copy made with claude --bg --resume losing its conversation when restarted before its first turn 
 Fixed one very long message making every later message fail with "Prompt is too long" on Bedrock, Vertex, Foundry and gateways, and with telemetry off 
 Fixed very long sessions' transcripts growing by gigabytes, and resuming slowly, because every compaction saved another list of all tool calls 
 Fixed Claude Desktop sessions overwriting the signed-in account in ~/.claude.json , which could switch a terminal or VS Code session on the same machine to another account or organization 
 Fixed being signed out when another program starts Claude Code and stops it right after its first answer, while your login is being renewed 
 Fixed skills synced from claude.ai failing with "Unknown skill" after another session renewed the login, and synced plugins disappearing on a computer signed in to two accounts or organizations 
 Fixed claude.ai connectors still showing as needing authentication in new sessions after you signed in to them again on claude.ai 
 Fixed an expired claude.ai login showing "This session belongs to another account" when a Console key or ant auth login profile is also saved 
 Fixed an ended subscription being reported as "Your organization has disabled Claude subscription access", or by /model as a raw "OAuth authentication is currently not allowed" error 
 Fixed some subscription logins showing as "Claude API", and messages blaming your organization for a spend limit or a usage credits setting that is your own 
 Fixed Claude apps gateway sessions defaulting to Opus 4.7 and Sonnet 4.6 instead of the newest Opus and Sonnet that the gateway offers 
 Fixed the Default, opus and sonnet models failing every turn when an ANTHROPIC_BASE_URL gateway refuses the newest model; turns now move to the previous one 
 Fixed claude --agent failing on the Claude API, Bedrock, Vertex and Foundry when the agent's model: opus (or another family) isn't available; it now steps down to an older model 
 Fixed tool calls failing with a missing parameter behind gateways that send a call's whole input at once instead of in pieces ( #117301 ) 
 Fixed CLAUDE_CODE_EXTRA_BODY failing all prompts when it turns thinking off on a model that allows it, and WebFetch and prompt hooks on one that refuses its thinking ( #99832 ) 
 Fixed background subagents in the desktop app, VS Code, claude -p and the SDK not resuming, after their command or Monitor finished, until the main conversation's first turn ended 
 Fixed a subagent refusing to continue after Claude stopped it, because it was told you had rejected its command 
 Fixed programs started by a stopped subagent staying alive, and a subagent's result getting lost after another agent messaged it, on Bedrock, Vertex and Foundry, or with telemetry off 
 Fixed a stopped teammate still running its queued tool calls 
 Fixed sessions still showing as needing input after you answered Claude's question while a background agent was running 
 Fixed cloud sessions starting a turn by themselves right after you press Stop because a notification was waiting; it is now read after your next turn 
 Fixed Remote Control messages going unanswered while the /remote-control dialog was open, and file links in Claude's replies not opening over Remote Control after Claude changed into a subfolder 
 Fixed wake-ups that Claude schedules for itself often running as a /loop that nobody started 
 Fixed /goal running past a turn limit such as "or stop after 20 turns", or stopping short of it 
 Fixed plan mode asking you to approve a blank plan when Claude hadn't saved the plan to its file, and losing a picture pasted into the approval prompt when you approved the plan 
 Fixed a plan approved with "clear context" starting without Claude being told its working directory, model, tools, agents and skills 
 Fixed the first turn after /goal , a ! command or an MCP prompt starting without plan mode's instructions 
 Fixed /compact and auto-compaction erasing the messages on screen in the classic renderer; they now stay in scrollback, except in screen reader mode 
 Fixed the spinner and elapsed time freezing in fullscreen on macOS and Linux after a file edit or after scrolling away and back 
 Fixed the / menu closing when typing a command or skill name with accented, Japanese, Chinese, Korean or Cyrillic letters 
 Fixed letters going missing after some emoji, and background sessions redrawing the whole pane at every small change, in tmux 3.7 
 Fixed an unknown-command error repeating in a loop after source ~/.zshrc or source ~/.bashrc when mise is set up 
 Fixed Grep on macOS repeating a finished search, and sometimes losing its matches, when a file in the folder is stored only online 
 Fixed built-in tool calls being refused when a PreToolUse hook in managed settings returned updatedInput with a field the tool doesn't have 
 Fixed plugins enabled by server-managed settings loading without their MCP servers, skills or agents in VS Code and the desktop app when those settings weren't cached 
 Fixed server-managed autoCompactWindow being ignored in sessions that start without cached managed settings; running sessions now also follow changes to a managed window 
 Fixed /reload-plugins not restarting a plugin's local MCP server that had failed to start, and mouse clicks not moving the cursor in a plugin's input field ( #116701 ) 
 Fixed /sandbox exclude being refused when --settings turns the sandbox on ( #98592 ), and claude doctor printing nothing when a macOS sandbox blocks the Keychain 
 Fixed Claude repeating a connector's action, such as sending an email, when a new message from you cut it off 
 Fixed Claude still saving memories in a conversation resumed with auto-memory turned off by CLAUDE_CODE_DISABLE_AUTO_MEMORY or --safe-mode 
 Fixed Claude not seeing why a command was flagged after you answer No to a dangerous rm , or to auto mode's prompt after repeated blocks, on Opus 5.5 and later models 
 Fixed claude -p --input-format stream-json failing with "This model does not support assistant message prefill" when a user message with empty content followed a reply 
 Fixed claude setup-token printing its token with a line break in narrow terminals, which made a copied token fail to sign in 
 Windows: Fixed conversation history losing messages when antivirus, backup or sync software briefly locked the transcript file 
 Windows: Fixed programs such as tail , grep and dev servers running on after a Monitor or npm run was stopped 
 Windows: Fixed Glob and Grep finding nothing for a pattern such as src/*.ts when searching a folder below the working directory 
 Windows: Fixed rows shifting one column further left on each line after opening a background session, until the window was resized 
 Improved reliability on recent macOS versions, where pasting text into the terminal could make the system end a session 
 Improved /model behind a Claude apps gateway: it now shows the Opus, Sonnet and Haiku versions that the gateway offers 
 Improved /mcp to list a project's .mcp.json servers that are pending approval or were rejected, with what to do about each 
 Improved auto mode on Bedrock, Vertex, Foundry and gateways: the safety check of a subagent's actions now reads your recent messages 
 Improved Node's fetch and https in the macOS and Linux sandbox: when they can't reach an allowed host, Claude is told to retry with NODE_USE_ENV_PROXY=1 , which sandbox auto-allow now accepts 
 Windows: Improved Grep and Glob speed by reusing one search process, including on Bedrock, Vertex and Foundry; to opt out, set USE_BUILTIN_RIPGREP=0 with rg on PATH 
 Updated Claude apps gateway defaults: to stay on an older Opus or Sonnet, set ANTHROPIC_DEFAULT_OPUS_MODEL or ANTHROPIC_DEFAULT_SONNET_MODEL 
 Changed /code-review in claude -p and VS Code, on Opus 5.5 and Fable below max effort, to look for missed bugs and hide minor findings; --include-nits or --include-pre-existing shows them 
 Changed auto mode to block a recursive delete that its safety check flags even if an ask rule covers it, where you can allow a blocked command; the rule's prompt opens once you allow a retry 
 Changed fullscreen scroll acceleration to be off by default in Terminal.app, Ghostty and Rex; set wheelScrollAccelerationEnabled to true to turn it back on 
 Changed commands over a minute old to move to the background when a subagent has a message, on Bedrock, Vertex and Foundry, or with telemetry off (not in claude -p or o

[... truncated for safety ...]

</details>
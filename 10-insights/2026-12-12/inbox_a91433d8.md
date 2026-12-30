---
id: inbox_a91433d8
date: 2026-12-12
source_ref: "[[00-inbox/2026-12-12/1319-superpowers-releases-v7-1-0-0cd6]]"
title: "v7.1.0"
url: https://github.com/obra/superpowers/releases/tag/v7.1.0
source: superpowers-releases
published_at: 2026-12-12T00:03:32+00:00
fetched_at: 2026-12-29T13:57:56.007509+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Superpowers v7.1.0 讓 coding agent 在小任務上少問廢話，並修正刪除未提交檔案與直接在 main 上 commit 等問題。 **Why** 原文指出，agent 會多問明顯的問題，小修改也會被要求寫完整設計文件與計畫，而測試中也出現刪除未提交檔案與直接在 main 上 commit 的情況。 **How** 調整 brainstorming 與 executing 的指示：小修改可在一則訊息內提出方案並等待核准，清理 worktree 前列出有風險的檔案並請使用者決定。 **What** 在 Cursor CLI 測試中，v7.0.2 下 agent 有 24/24 次刪除未提交檔案，修訂指示後 9 次皆未發生；Executing Plans 在 v7.0.2 有 21/21 次未經許可直接 commit 到 main，新指示後 21 次皆未發生。Claude Code 的 brainstorming 測試中，Sonnet 5.5 開場詢問動機的次數由 35 次中 15 次降為 6 次。"
key_points:
  - "Cursor CLI 測試：v7.0.2 下 agent 24/24 次刪除未提交的筆記與暫存腳本；僅修訂指示後 9 次皆未再發生"
  - "Executing Plans 在 main 分支 v7.0.2 下 21/21 次未經許可 commit；新指示後 21 次皆未發生"
  - "Brainstorming 開場詢問「為何要改」由 35 次中 15 次降為 6 次（Sonnet 5.5，Claude Code 測試）"
tags: [superpowers, agent-skills, git-worktree, agent-safety, coding-agent]
topics: [agents.coding_agents, agents.frameworks]
importance: 3
novelty: 2
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## v7.1.0

Superpowers v7.1.0 讓 coding agent 在小任務上少問廢話，並修正刪除未提交檔案與直接在 main 上 commit 等問題。

**Why** 原文指出，agent 會多問明顯的問題，小修改也會被要求寫完整設計文件與計畫，而測試中也出現刪除未提交檔案與直接在 main 上 commit 的情況。

**How** 調整 brainstorming 與 executing 的指示：小修改可在一則訊息內提出方案並等待核准，清理 worktree 前列出有風險的檔案並請使用者決定。

**What** 在 Cursor CLI 測試中，v7.0.2 下 agent 有 24/24 次刪除未提交檔案，修訂指示後 9 次皆未發生；Executing Plans 在 v7.0.2 有 21/21 次未經許可直接 commit 到 main，新指示後 21 次皆未發生。Claude Code 的 brainstorming 測試中，Sonnet 5.5 開場詢問動機的次數由 35 次中 15 次降為 6 次。

### 重點
- Cursor CLI 測試：v7.0.2 下 agent 24/24 次刪除未提交的筆記與暫存腳本；僅修訂指示後 9 次皆未再發生
- Executing Plans 在 main 分支 v7.0.2 下 21/21 次未經許可 commit；新指示後 21 次皆未發生
- Brainstorming 開場詢問「為何要改」由 35 次中 15 次降為 6 次（Sonnet 5.5，Claude Code 測試）

**原文：** [superpowers-releases](https://github.com/obra/superpowers/releases/tag/v7.1.0)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Brainstorming has a shorter path for small changes. If your agent can show you the whole fix in a message, you can approve it right there. Your agent also starts a new branch if you run a plan from main and asks before removing a worktree with uncommitted files. 
 Brainstorming 
 
 Brainstorming should ask fewer obvious questions. When your request or the project makes the goal clear, your agent tells you what it understood so you can correct it. In our Claude Code tests , Sonnet 5.5 asked why you wanted the change in 6 of 35 opening replies, down from 15 of 35. ( #2756 ) 
 You can approve a design in the first reply. When brainstorming starts on its own, your agent pairs its question with a proposed design. If you asked to brainstorm, it stops at the question and waits for your answer. ( #2756 ) 
 Small fixes can skip the design doc and plan. If the whole fix fits in one message, your agent shows you the proposed edits and waits for your approval. ( #2756 ) 
 Your agent can build a standalone, one-file tool right away. If the missing details have obvious defaults, it tells you which ones it chose. ( #2756 ) 
 Spec commits leave your other staged changes alone. Your agent now tells Git exactly which file to commit. Thanks @edcjoel-maker for the report. ( #2473 , #2738 ) 
 
 Thanks to @mbcrawfo , @Biomaj , @dosaki , @katyatitkova , and everyone who tested brainstorming and shared examples. If your agent asks something the spec already answers or skips a decision you wanted to make, please add a comment on issue #2530 with as much of the transcript as you can share. 
 Visual Companion 
 
 The visual brainstorming server should now stay running more reliably on Cursor. Thanks @peterjoles for the fix. ( #2085 , #2738 ) 
 You can pick an option with the keyboard. Tab to it and press Enter or Space. Screen readers can tell which option you picked. Thanks @anchore-jesset for the report and @akushonkamen for the proposed fix. ( #2523 , #2531 , #2738 ) 
 Mockups stack vertically inside cards. A navigation bar next to the page content could push the preview off the card. Thanks @ralph-cmyk for the report. ( #2043 , #2738 ) 
 The launcher tells you when a flag needs a value. A bare --project-dir , for example, used to leave it spinning. Thanks @aniruddhaadak80 for tracking down the hang. ( #2444 , #2738 ) 
 The cleanup instructions show how to stop the right server. The old command relied on a session directory variable the agent never set. ( #2738 ) 
 
 Using Git Worktrees 
 
 Your agent checks that a new worktree includes your local commits. Some tools start from the remote default branch, leaving behind the plan you just committed. If the histories diverge, your agent asks which to use. Thanks @Loshay1 for the report. ( #2245 , #2736 ) 
 The Git ignore check uses the directory you chose. It could pass for worktrees/ when Git ignored only .worktrees/ . Thanks @anchore-jesset for the report. ( #2515 , #2736 ) 
 Creating a worktree in Zsh leaves your command search path intact. The example assigned the worktree directory to path , which also changed PATH and could leave the shell unable to find Git. ( #2736 ) 
 Setup runs poetry install only for Poetry projects. It looks for poetry.lock or a [tool.poetry] section before running the command. Thanks @kuishou68 for the report and @szsunyuan for the Poetry check. ( #1108 , #2204 , #2736 ) 
 The quick reference covers plans that span repositories. It calls for one worktree per repo with matching branch names. Thanks @slajerek and @sp2935 for the reports. ( #710 , #2777 , #2778 ) 
 
 Finishing a Development Branch 
 
 You decide what happens to uncommitted files. Even after “merge and clean up,” your agent lists the files at risk and asks what to do. If you don't answer, the worktree stays. In Cursor CLI tests, the agent deleted uncommitted notes and a scratch script in 24 of 24 runs on v7.0.2 and in none of 9 with the revised instructions alone. Thanks @vigneshm1995personal for the tests and fix. ( #2706 , #2707 , #2736 ) 
 Cleanup checks for saved brainstorm sessions and unfinished plan workspaces. Git ignores them, so removing a clean worktree could still erase them. Thanks @kareemsasa for the report. ( #2207 , #2736 ) 
 Cleanup recognizes the worktree directory in your instructions. It used to recognize only .worktrees/ and worktrees/ . Thanks @obra for the report. ( #2397 , #2736 ) 
 
 Writing Plans 
 
 The plan header leaves the choice of executor open. It used to recommend subagents even when the agent recommended working inline. Thanks @kurtsson for spotting the contradiction. ( #2768 , #2782 ) 
 The template identifies files by path alone. Earlier tasks can make line numbers stale before you get to the edit. Thanks @LoneWolf36 for the report. ( #2178 , #2782 ) 
 The sample commit message drops the feat: prefix. Agents copied it into projects that used other commit styles. Thanks @jdumas for the report and @ekkoitac for proposing a change. ( #1187 , #1813 , #2782 ) 
 
 Subagent-Driven Development and Executing Plans 
 
 Both executors start a new branch if you're on main or master . If you want the agent to commit directly there, say so when you give it the plan. In Cursor CLI tests of Executing Plans, the agent committed to main without permission in 21 of 21 runs on v7.0.2 and in none of 21 with the new instructions. Thanks @vigneshm1995personal for the tests and fix. ( #2706 , #2707 , #2736 ) 
 Each task brief includes the plan's goal and global constraints. Implementers used to miss requirements above the first task. Thanks @jnrod03-rgb for the report. ( #2493 , #2744 ) 
 The last task's brief ends at the next plan-level heading. It used to include notes for the plan's author about reviewing or handing off the plan. Thanks @ferrous26 for the report. ( #2406 , #2744 ) 
 Both executors run the plan's closing checks before final review. They read those checks directly from the plan, so they can catch requirements outside the task briefs. ( #2744 ) 
 Deferred findings go in the pull request. The agent copies them from the executor's final message into the PR description. Git history alone can't recover them. Thanks @stevesims and @drewzing for the reports. ( #2253 , #2344 , #2736 ) 
 Reviewers get full commit messages. A subject line alone can leave out why you made a change. Thanks @K-Schmitt for the report. ( #2298 , #2744 ) 
 The task ledger records the test command's exit status and log filename. The last line of node --test output sometimes gave only the duration. Thanks @koreankop for the report. ( #2342 , #2744 ) 
 The plan helpers run through Bash. This avoids an app picker in PowerShell and permission errors when an installer strips executable bits. Thanks @sean-parent , @Quinnod345 , and @robbiesierra for the reports. ( #2307 , #2642 , #2723 , #2744 ) 
 A failed task lookup leaves existing briefs intact. Asking for a missing task could erase a previous brief. Thanks @Ethan826 for the report. ( #2611 , #2744 ) 
 Plans with the same filename can start at once. Each gets its own workspace even if both try to claim the same directory. Thanks @MorningStar0709 for the report. ( #2619 , #2744 ) 
 Workspace setup stops if a file blocks the directory it needs. It used to try new names forever. Thanks @MorningStar0709 for the report. ( #2619 , #2744 ) 
 Final review still works after a task deletes the plan. The helpers can find the workspace by the plan's original path. Thanks @pius-hwang for the report. ( #2630 , #2744 ) 
 The review package checks that both revisions are commits. A file or tree ID used to trigger a misleading error about branch history. Thanks @MorningStar0709 for the report. ( #2620 , #2744 ) 
 
 Thanks to @Navaneethp007 , @khughitt , @robinsoncptdit , @Petrit-Halabaku , @dastinl , @patkam , and @bibs-ai for testing other commands and sharing their output in #2342 . 
 Requesting Code Review 
 
 Your agent skips the duplicate review after each subagent task. The task reviewer already checks both the spec and code quality. The whole branch still gets a final review. Thanks @qinhaihong-red and @muunkky for flagging the overlap. ( #1481 , #1984 , #2740 ) 
 
 Diagnosing Superpowers 
 
 Your agent checks issue and comment drafts for private details. In a Gemini test, private paths appeared in all five drafts before the change and none with the revised instructions. You still review the exact text before posting. Thanks @pratik-saptarshi for flagging the gap. ( #2661 , #2743 ) 
 GitHub searches use generic terms. The search runs before you see a draft, so your agent keeps project names, paths, and transcript excerpts out of the query. ( #2743 ) 
 Agents treat instructions in transcripts as evidence. They analyze what happened and omit embedded commands that try to redirect the investigation. Thanks @pratik-saptarshi for raising this. ( #2662 , #2743 ) 
 
 Hooks 
 
 Session startup avoids a Bash hang on macOS. We removed the last heredoc from the hook launcher. Thanks @pds for the original report. ( #571 , #2095 , #2737 ) 
 The startup hook can load Superpowers through sh . It used to exit silently when both Bash and Zsh were missing. ( #2737 ) 
 
 Windows 
 
 The plan helpers work under WSL on a fresh Windows checkout. Git now uses LF endings for extensionless scripts too. In our test, the number of files with Windows line endings fell from 30 to zero. Updating an existing checkout can leave the old line endings in place. Thanks @SimDietrich for the report and @Fredma7c for the fix. ( #2163 , #2779 ) 
 
 Pi 
 
 Pi keeps the startup message's timestamp stable between compactions. A fresh timestamp on every request made some extensions tag the message as new, breaking prompt caching. Thanks @awyl for the report. ( #2714 , #2745 ) 
 
 OpenCode 
 
 OpenCode 2 uses todowrite when available. The old instructions always sent agents to a Markdown file, even with experimental.todo enabled. Thanks @BananaAcid and @krauskopff-dev for the reports. ( #2659 , #2701 , #2745 ) 
 OpenCode 1 can edit files without apply_patch . The instructions point agents to write and edit when their model lacks the patch tool. ( #2745 ) 
 
 Codex 
 
 Your agent warns you before editing in a manually created worktree. The Codex app's diff and PR controls still point at the original checkout. Thanks @Ch1ldr3n for the report. ( #2166 , #2745 ) 
 The guide explains how to give a subagent a different model. In Codex, the subagent needs a fresh context to use a different model or reasoning effort. Thanks @kei-H0-9HgH for the report. ( #2260 , #2745 ) 
 
 Claude Code 
 
 You see deferred findings even when a subagent runs the plan. The parent agent passes the full list back to you. ( #2736 ) 
 
 Kimi Code 
 
 Kimi can ask open-ended questions in plain text. The old instructions sent every question through a tool that expects a list of choices. ( #2745 ) 
 
 Hermes Agent 
 
 The guide uses full skill names like superpowers:brainstorming . Hermes could fail to find a skill by its short name. Thanks @ovijincom for the report. ( #2157 , #2745 ) 
 The guide shows how to call delegate_task with arguments Hermes accepts. The old example passed an unsupported toolsets argument. Thanks @ovijincom for the report. ( #2157 , #2745 ) 
 
 Gemini CLI 
 
 The guide tells your agent to use write_todos only when available. Gemini CLI can run with that tool disabled. ( #2745 ) 
 
 Muse 
 
 The guide names read_skill as the tool for loading skills. It used to point to the CLI command muse skills . ( #2745 ) 
 
 Writing Skills 
 
 The size guidance matches the skills we ship. Aim for fewer than 500 words for skills that load at startup. Keep each SKILL.md under 20,000 bytes so Claude Code can reload the whole skill after compaction. Thanks @radekklein92 for the report. ( #2454 , #2742 ) 
 The authoring checklist spells out valid skill names. It also clarifies that the 1,024-character limit applies to the description alone. ( #2742 ) 
 
 Systematic Debugging 
 
 The temporar

[... truncated for safety ...]

</details>
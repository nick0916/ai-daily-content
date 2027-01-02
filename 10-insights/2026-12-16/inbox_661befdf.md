---
id: inbox_661befdf
date: 2026-12-16
source_ref: "[[00-inbox/2026-12-16/0330-uber-engineering-uber-swe-benchmark-scoring-coding-agents-174e]]"
title: "Uber SWE Benchmark: Scoring Coding Agents on Our Own Merged Pull Requests"
url: https://www.uber.com/us/en/blog/uber-swe-benchmark/
source: uber-engineering
published_at: 2026-12-16T00:00:00+00:00
fetched_at: 2027-01-02T03:34:06.112980+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用自家工程師已合併的 pull request 出題，測試各家 AI 寫程式代理在 Uber 自己的程式碼上誰最好用、多少錢。 **Why** Uber 超過 70% 的 PR 已由本地或雲端 coding agent 產生，而公開排行榜的任務來自遠小於 Uber monorepo 的開源專案、不用 Uber 的建置系統，且多半只看測試是否通過，無法回答「哪個模型最適合我們的程式碼」。 **How** 從 3 個 monorepo 已合併且有人類審查留言的 PR 萃取任務，把描述改寫成只講目標的指令，在固定 base commit 的沙盒中重放並封鎖會洩漏答案的 git 指令；評分分兩階段：B1–B6 機器檢查 gate（建置與 lint、隱藏測試、範圍限制、覆蓋率等）決定對錯，再以 uReview 檢查清單與 LLM 裁判的幾何平均評品質，綜合分數 S = 通過率 × 通過 patch 的平均品質。 **What** UberBench 含 1,075 個任務（go-code 34%、java-code 39%、uber-one 28%），已跑 5 家供應商的 19 個模型，並在 go-code 上掃描超過 60 種模型與推理強度設定，同時量測每任務成本（他家成本為牌價乘 token 數，屬下限）。go-code 上 S 的 95% 信賴區間約 ±0.035，兩者差距約 0.07 以上才視為有差異。文中預告有四項發現，但提供的內容在結果段落前被截斷，因此無法在此列出具體模型排名。"
key_points:
  - "規模：1,075 個任務、19 個模型、5 家供應商；2026 年 2 月至 10 月每週 agentic 請求成長 15 倍，超過 70% 的 PR 由 coding agent 產生"
  - "評分：B1–B6 gate（建置/lint、隱藏 fail-to-pass 測試、既有測試與不得改測試、範圍限制、go-code 覆蓋率 ≥80%）＋品質（uReview 與 LLM judge 的幾何平均）；S = 通過率 × 平均品質，另附通過率與品質供對照"
  - "可信度：任務來自私有 repo、封鎖 git log/blame 等洩漏解答的指令（早期曾發現模型用此讀到解答 commit）、以 bootstrap 95% CI 排名（下界高於對方上界才算較高）；作者也承認無法保證模型訓練時沒看過這些任務"
tags: [coding-agents, benchmark, swe-bench, uber, model-evaluation, cost-per-task]
topics: [agents.coding_agents, engineering.evals]
importance: 4
novelty: 4
insight_quality: 4
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## Uber SWE Benchmark: Scoring Coding Agents on Our Own Merged Pull Requests

用自家工程師已合併的 pull request 出題，測試各家 AI 寫程式代理在 Uber 自己的程式碼上誰最好用、多少錢。

**Why** Uber 超過 70% 的 PR 已由本地或雲端 coding agent 產生，而公開排行榜的任務來自遠小於 Uber monorepo 的開源專案、不用 Uber 的建置系統，且多半只看測試是否通過，無法回答「哪個模型最適合我們的程式碼」。

**How** 從 3 個 monorepo 已合併且有人類審查留言的 PR 萃取任務，把描述改寫成只講目標的指令，在固定 base commit 的沙盒中重放並封鎖會洩漏答案的 git 指令；評分分兩階段：B1–B6 機器檢查 gate（建置與 lint、隱藏測試、範圍限制、覆蓋率等）決定對錯，再以 uReview 檢查清單與 LLM 裁判的幾何平均評品質，綜合分數 S = 通過率 × 通過 patch 的平均品質。

**What** UberBench 含 1,075 個任務（go-code 34%、java-code 39%、uber-one 28%），已跑 5 家供應商的 19 個模型，並在 go-code 上掃描超過 60 種模型與推理強度設定，同時量測每任務成本（他家成本為牌價乘 token 數，屬下限）。go-code 上 S 的 95% 信賴區間約 ±0.035，兩者差距約 0.07 以上才視為有差異。文中預告有四項發現，但提供的內容在結果段落前被截斷，因此無法在此列出具體模型排名。

### 重點
- 規模：1,075 個任務、19 個模型、5 家供應商；2026 年 2 月至 10 月每週 agentic 請求成長 15 倍，超過 70% 的 PR 由 coding agent 產生
- 評分：B1–B6 gate（建置/lint、隱藏 fail-to-pass 測試、既有測試與不得改測試、範圍限制、go-code 覆蓋率 ≥80%）＋品質（uReview 與 LLM judge 的幾何平均）；S = 通過率 × 平均品質，另附通過率與品質供對照
- 可信度：任務來自私有 repo、封鎖 git log/blame 等洩漏解答的指令（早期曾發現模型用此讀到解答 commit）、以 bootstrap 95% CI 排名（下界高於對方上界才算較高）；作者也承認無法保證模型訓練時沒看過這些任務

**原文：** [uber-engineering](https://www.uber.com/us/en/blog/uber-swe-benchmark/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Uber SWE Benchmark: Scoring Coding Agents on Our Own Merged Pull Requests

Summary

Introduction

Why We Built Our Own Benchmark

Why a Coding Benchmark Is Hard to Build

How We Build the Benchmark

Grading and Scoring

Running the Benchmark at Scale

What the Results Show

How We Use the Benchmark Today

What's Next?

Conclusion

Acknowledgments

VP, Distinguished Engineer

Technical Fellow

Senior Staff Engineer

More than 70% of pull requests at Uber are now attributed to local or cloud coding agents, and weekly agentic requests grew 15 times between February and October 2026. Each of those sessions runs on a model someone chose, and public leaderboards can’t say which model is best on our code. We built the Uber SWE Benchmark from pull requests that our own engineers merged in 3 Uber monorepos, scored 19 models from 5 vendors on 1,075 tasks, and measured cost per task next to score. Four findings apply to any company making this choice.

More than 70% of pull requests at Uber are now attributed to local or cloud coding agents, and weekly agentic requests grew 15 times between February and October 2026. Engineers use them interactively in Claude CodeTM, OpenAI CodexTM and OpenCodeTM, and a growing set of managed agents opens pull requests, reviews code, and triage alerts with an engineer reviewing the result. Each of those sessions runs on a model someone chose, and new models from several labs arrive every few weeks. Each new model changes score, cost, and speed at the same time.

Public leaderboards answer part of the question. Their tasks come from open-source repositories that are a small fraction of the size of our monorepos, they don’t use our build system, and most of them grade a patch only on whether tests pass. We built the Uber SWE Benchmark, also called UberBench , to score coding agents on the work our engineers do, in the repositories where they do it.

UberBench has 1,075 tasks mined from merged pull requests across 3 Uber monorepos: 34% in go-code (Go), 39% in java-code (Java), and 28% in uber-one (Python). Each task replays a real change from its base commit inside a sandbox. The agent's patch must build, pass the hidden tests from the original pull request, We have run 19 models from 5 vendors on all 3 repositories and swept reasoning effort across over 60 model and effort settings on go-code.

This blog covers why we built the benchmark, how tasks are built, how patches are graded and scored, how the benchmark runs, what the results show, and how we use them.

Results are from the benchmark dashboards as of December 15, 2026. Costs for other vendors are list price multiplied by tokens used, which is a lower bound, and are marked with an asterisk (*). Model names are the vendors' public names.

Agent sessions at Uber run in four layers, described in more detail in our blog about running the software factory efficiently . Table 1 lists them. In the specialized layer, each agent has a defined unit of work, so each has a cost per unit of work.

Layer

Examples

Unit of cost

Specialized agents Agent-driven, human in the loop

Minion turns an intent into a pull request; uReview reviews a pull request; Agentic XP turns a finished experiment into a readout; Conan AI turns an alert into a root-cause analysis; Fawkes runs scheduled code maintenance

Per merged PR, per review, per readout, per alert, per cleanup

General agents

Cortana runs agentic tasks with any skill and no setup

Per query

Sessions with skills

Interactive sessions on a laptop using more than 3,600 shared agent skills

Per session

Raw sessions

Claude Code, Codex and OpenCode, with the engineer supplying prompt, context and steering

Per session

Table 1: Where agent sessions run at Uber and how each layer's cost is measured.

As more work moves into managed agents, the choice of model moves from the engineer to the agent. That choice has to be made per task type. For each specialized agent, we take the narrowest task it performs, build a benchmark for that task, and run the model on the Pareto frontier of score and cost. UberBench is the benchmark for the code-generation task.

A typical language-model evaluation sends one prompt, receives one answer, and compares it with a reference or asks a judge. It runs in seconds and needs no environment. A coding-agent task is a full engineering session. Table 2 compares the two.

Typical LLM evaluation

Coding-agent benchmark

Interaction

One prompt, one answer

Multi-turn session: read code, edit, build, test, repeat. About 35 turns per task

Size of a run

Thousands of tokens, seconds

0.7 million to 9 million input tokens and 2.5 to 23 minutes per task

Environment

None

A sandbox per run: monorepo checkout at the base commit, Bazel, pinned toolchain, dependency caches

Grading

String match or a judge

Reproducibility

Same prompt, same input

Same start state every run; flaky tests, clock-dependent tests and live-service dependencies found and excluded

Task supply

Public datasets

Private tasks mined from merged pull requests, because public tasks end up in training data

Table 2: A typical model evaluation compared with a coding-agent benchmark task.

The massive scale of our repositories adds to the cost of every run. Across our three main monorepos (Go, Java, and Python), we track millions of files and tens of gigabytes of code. For example, a single go-code working tree is over 40 GB, meaning just setting up a clean environment takes significant time. The tasks themselves are also substantial: more than half of our measured go-code tasks changed over 100 lines of code.

Figure 2: The 3 Uber monorepos in UberBench. Tracked files and content on the main branch on October 4, 2026.

Every task starts as a change an Uber engineer merged. Figure 3 shows the six steps that turn it into a graded task.

Figure 3: The task authoring pipeline.

A merged pull request gives a base commit and a gold diff. For go-code, selection started from about 50,000 coding-agent sessions, which produced about 1,075 candidate pull requests. Only merged pull requests were kept, and pull requests with no human review comment were dropped, so every task has passed human review once already. The go-code corpus has 363 tasks: 243 from coding-agent sessions and 120 mined from pull request history. java-code has 416 tasks and uber-one has 296, and both are built with the same method as go-code.

A pull request description usually describes the solution, so it’s rewritten as what a teammate would be told before starting: the goal and not the method. For example, a description that names the new entity, its fields and the method to add becomes an instruction that states only the behavior to build. However, when a hidden test calls a new exported name, the instruction can’t reveal it, so the agent has to choose a compatible name.

Each task gets a pinned environment: the repository at its base commit, the toolchain, and dependency caches. Our first runs used git worktrees on shared developer machines, and four shards sharing one machine hit stale git index locks. Each run now gets its own clean environment, described later.

The gold diff is split into the fix, which is held out, and the tests, which become the oracle. Scope limits on files and lines are recorded, and each changed package gets one Bazel test target.

Before a task enters the corpus, it must pass a validity check on a clean checkout at the base commit. The gold tests alone must fail, or the oracle proves nothing; this check caught a pull request whose test only renamed fixtures. The full gold patch must then build, test, and lint clean. Each check is a Bazel round trip of 5 to 20 minutes on a cold target, which makes validation the main cost of building tasks.

Two kinds of leak would inflate scores. The first is the answer itself. The gold tests are held out from the agent, and gate B3 fails any patch that edits tests. The checkout sits at the base commit, but the solution commit is still reachable in git history, so runs block the git commands that reveal it: log, reflog, rev-list, blame, listing other branches, and showing any commit other than HEAD. We added the block after an early run showed a model reading the solution commit that way. In the plan evaluation, the coders receive neither the gold patch nor the git history.

The second is training data. The tasks come from private repositories and aren’t published, so they aren’t in public datasets. We can’t inspect what a vendor's model saw in training, so we do not claim that every model is seeing the tasks for the first time.

A model's patch is graded in two stages. Machine-checked gates decide whether the patch is correct, and a quality review scores how good a correct patch is. Figure 4 shows how the two combine into one score.

Figure 4: Gates and quality review combine into the composite score S.

Table 3 before any model runs, as described in the validation step above.

Gate

Check

Runs on

B1

The patch builds and passes lint

Every model patch

B2

The hidden fail-to-pass tests from the merged pull request now pass

Every model patch

B3

Existing tests still pass, and the patch doesn’t edit the tests

Every model patch

B4

The gold tests fail without the fix, and the gold patch builds, tests and lints clean

Each task, once

B5

The patch stays within the file and line scope of the original change

Every model patch

B6

The patch’s tests execute at least 80% of the Go lines it changes (measured with bazel coverage)

Every go-code model patch

Table 3: The benchmark gates.

A patch that clears the gates is scored for quality in two ways. A uReview checklist review applies the same checks our code review agent applies to engineers' pull requests. An LLM judge compares the patch with the gold patch. The first rubric had four items, shown in Table 4. Each item is scored 1 to 5 and normalized, and the result is the median of three judge votes.

Rubric item

Weight

Idiomatic code

0.30

Error handling

0.20

Test quality

0.25

Minimal scope

0.25

Table 4: Quality rubric items and weights.

The judge reads the task instruction, the gold patch and the candidate patch, and decides whether the candidate solves the same underlying problem, even when the implementation differs. It returns one of four verdicts and a score from 0 to 1:

Each patch's quality is the geometric mean of its uReview score and its judge score, so a patch has to do well on both. The judge's score is used as returned, except that a different but valid approach counts as 1.0, so a patch isn’t marked down for differing from the human solution. A patch the judge marks incorrect scores low on quality but isn’t zeroed, because only the gates can zero a patch.

The leaderboard metric is the composite score S, the gate pass rate multiplied by the mean quality of passing patches:

S = P̂ × Q̄

gate pass rate × mean quality of passing patches

A model that passes more tasks with lower-quality patches can score the same as a model that passes fewer tasks with better patches, so we report the gate pass rate and the mean quality next to S. Table 5 shows three tasks from the pilot.

Pilot task

What the model did

Gates

Score

Deployment config reconciler

Correct and idiomatic; all three judge votes 4 of 5

All pass

0.75

Multi-file change

Functionally correct, but touched 15 files against a limit of 10

Failed B5, scope

0.00

New test target

Listed a test file in BUILD.bazel that it never created

Failed B1, build

0.00

Table 5: Pilot tasks and how the gates scored them.

We compute a 95% bootstrap confidence interval for every score. On go-code the interval on S is about ±0.035, so two scores need to differ by about 0.07 before their intervals separate, and smaller gaps shouldn’t be read as a difference. Ranks follow the rule that Chatbot Arena and Scale use: a model ranks above another only when its lower confidence bound is above the other's upper bound. Models whose inte

[... truncated for safety ...]

</details>
---
id: inbox_44cc7db5
date: 2026-12-27
source_ref: "[[00-inbox/2026-12-27/1318-simon-willison-publishing-git-repos-with-a-static-site-6d98]]"
title: "Publishing Git repos with a static site generator"
url: https://simonwillison.net/2026/Dec/27/git-repos-static/
source: simon-willison
published_at: 2026-12-27T12:25:25+00:00
fetched_at: 2026-12-29T13:31:28.716862+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "不靠 GitHub，只用靜態檔案伺服器就能公開提供 Git repo 供人唯讀 clone。 **How** 利用 Git 的「dumb protocol」，以 HTTP 提供靜態檔案來服務 repo 的唯讀副本。 **What** Alex Chan 用此方式把公開專案從 GitHub 遷移到自己的靜態主機，並搭配靜態網站產生器發布；Simon Willison 轉介自 Lobste.rs。"
key_points:
  - "Git dumb protocol 可用純靜態檔案經 HTTP 提供唯讀 repo"
  - "Alex Chan 已將公開專案從 GitHub 遷到自有靜態主機"
  - "做法搭配靜態網站產生器，不需專用 Git 伺服器"
tags: [git, dumb-protocol, static-site, self-hosting, open-source]
topics: [engineering.architecture]
importance: 2
novelty: 3
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## Publishing Git repos with a static site generator

不靠 GitHub，只用靜態檔案伺服器就能公開提供 Git repo 供人唯讀 clone。

**How** 利用 Git 的「dumb protocol」，以 HTTP 提供靜態檔案來服務 repo 的唯讀副本。

**What** Alex Chan 用此方式把公開專案從 GitHub 遷移到自己的靜態主機，並搭配靜態網站產生器發布；Simon Willison 轉介自 Lobste.rs。

### 重點
- Git dumb protocol 可用純靜態檔案經 HTTP 提供唯讀 repo
- Alex Chan 已將公開專案從 GitHub 遷到自有靜態主機
- 做法搭配靜態網站產生器，不需專用 Git 伺服器

**原文：** [simon-willison](https://simonwillison.net/2026/Dec/27/git-repos-static/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Publishing Git repos with a static site generator 
Lovely piece of work by Alex Chan, who migrated their public projects from GitHub to their own static hosting by taking advantage of Git's " dumb protocol ", which supports serving a read-only copy of a repository using static file served over HTTP.

 Via Lobste.rs 

 Tags: git , open-source

</details>
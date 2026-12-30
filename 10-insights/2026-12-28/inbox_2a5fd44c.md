---
id: inbox_2a5fd44c
date: 2026-12-28
source_ref: "[[00-inbox/2026-12-28/1319-claude-mem-releases-v18-0-0-40f0]]"
title: "v18.0.0"
url: https://github.com/thedotmack/claude-mem/releases/tag/v18.0.0
source: claude-mem-releases
published_at: 2026-12-28T04:29:17+00:00
fetched_at: 2026-12-29T13:56:21.258661+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓 claude-mem 在本機用一般檔案記住你的偏好與生活脈絡，並由你決定開放哪些部分。 **Why** 過去的記憶只記工作內容，不認識使用者本人（人際、喜好及其變化）。 **How** 資料存在使用者電腦的資料夾，35 個生活面向可各自開放、關閉或鎖定；匯入舊郵件、聊天與檔案需使用者同意，新品味與舊品味並存而非覆蓋。 **What** 透過 `/me`（Claude Code）、`$claude-mem:me`（Codex）或 `npx claude-mem me` 開啟本機個人頁，故事可配圖（自有照片優先，其餘可選 Unsplash、簡筆畫、ChatGPT 方案或自備 image key）；每個 session 最多顯示四次邀請。"
key_points:
  - "35 個生活面向可逐一開放、關閉或鎖定，也能用一句「everyday, no family, never money」統一設定"
  - "匯入舊資料前需使用者明確同意，只在使用者點名某面向時才讀取私人部分"
  - "故事配圖時，只有簡短場景描述會離開電腦；自有照片優先使用"
tags: [personal-memory, privacy, claude-mem, local-first, opt-in]
topics: [agents.coding_agents, product_and_org.product, security]
importance: 3
novelty: 4
insight_quality: 2
insight_type: announcement
deep_dive_candidate: false
deep_dive_approved: false
---

## v18.0.0

讓 claude-mem 在本機用一般檔案記住你的偏好與生活脈絡，並由你決定開放哪些部分。

**Why** 過去的記憶只記工作內容，不認識使用者本人（人際、喜好及其變化）。

**How** 資料存在使用者電腦的資料夾，35 個生活面向可各自開放、關閉或鎖定；匯入舊郵件、聊天與檔案需使用者同意，新品味與舊品味並存而非覆蓋。

**What** 透過 `/me`（Claude Code）、`$claude-mem:me`（Codex）或 `npx claude-mem me` 開啟本機個人頁，故事可配圖（自有照片優先，其餘可選 Unsplash、簡筆畫、ChatGPT 方案或自備 image key）；每個 session 最多顯示四次邀請。

### 重點
- 35 個生活面向可逐一開放、關閉或鎖定，也能用一句「everyday, no family, never money」統一設定
- 匯入舊資料前需使用者明確同意，只在使用者點名某面向時才讀取私人部分
- 故事配圖時，只有簡短場景描述會離開電腦；自有照片優先使用

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v18.0.0)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Personal AI: type /me 
 Claude-Mem has always remembered your work. Now it can know you: your stories, the people who matter to you, and what you like and how that changed. It lives in a folder of plain files on your own computer, and you decide what it may look at. ( #8320 ) 
 
 Open it with /me in Claude Code, $claude-mem:me in Codex, or npx claude-mem me in a terminal. Your page opens at http://localhost: /me . Until you start yours, it shows an example, and its first story has the film. 
 Nothing is read until you say so. There are 35 parts of a life to open, close or lock, and one line answers all of them: "everyday, no family, never money". The private side opens only when you name a part. 
 It works from what you already have. With your yes, Claude goes through the old mail, chats, pages and folders you choose, and writes down what it finds with dates. A new taste sits beside the old one instead of replacing it. 
 Your stories have pictures. Your own photos come first. For the rest you choose free Unsplash photos, simple drawings, your ChatGPT plan through Codex, or your own image key. Only a few plain words for each scene leave your computer. 
 It comes along. Put me.md in top of mind, and asking for dinner in any project brings up what you like. Locked parts stay out. 
 An invitation shows in Claude Code and Codex at most four times, a day apart, in place of the Wrapped one. Watch plays the film right there. Close it once, or run npx claude-mem me hide , and it's gone for good. /2026 still opens your Wrapped. 
 
 How it works 
 Top of mind 
 
 The rules and tools you keep coming back to are kept as observations, and what fits a prompt is picked from one cached list. ( #8225 ) 
 
 Codex, OpenCode and other agents 
 
 Subagents: their findings, summaries and replies stay with the right session, branch and turn. ( #8241 , #8247 , #8269 , #8270 , #8274 , #8279 , #8289 , #8291 by @JennyMa11 , #8298 by @LuckVd ) 
 Codex: a failed prompt submit no longer files later findings under the wrong prompt. ( #8322 by @Puipipi ) 
 OpenCode, Pi and DSH keep memory to the Git branch you have checked out, also when its name holds unusual spaces. ( #8245 , #8257 , #8264 , #8266 , #8277 by @JennyMa11 , #8271 by @Wrestle7 , #8324 by @Afloat16 ) 
 A HaryAI preset for the OpenAI-compatible provider, and fewer calls at once to bridges on your own computer. ( #8285 by @sunsiyuan , #8226 by @Screddyice ) 
 Messages between agents stay out of your own turns. ( #8284 by @JennyMa11 , #8286 by @LuckVd ) 
 
 Search and memory 
 
 Chinese, Japanese and Korean words are found in archived conversations, and so are file names with accents saved in another form. ( #8310 , #8316 by @Elifanny ) 
 Exact paths and file names come before partial matches, Greek prefixes match, and searches by date keep their keyword scores. ( #8287 , #8309 , #8272 by @liugedragon ) 
 A date limit given as a month or a year covers all of it. ( #8319 by @Elifanny ) 
 Substring search and neighbor lookups read less. ( #8313 by @vieGPT , #8304 by @liugedragon ) 
 Replies from memory tools stay within their size and keep the answer. ( #8275 , #8288 by @hyofeng , #8262 , #8282 by @JennyMa11 , #8280 by @liuyinchu ) 
 Changing a filter refreshes the memory a new session starts with, and a retry keeps the main agent's findings. ( #8263 , #8265 by @JennyMa11 ) 
 Imported memories keep their branch, commit and thread. ( #8267 by @liugedragon , #8299 by @praffulomg ) 
 
 My Work and the viewer 
 
 Request titles are whole: from bash, after a list or a code block, and past an abbreviation. ( #8307 , #8308 , #8314 by @Kelpy2004 , #8237 by @mihirr-spec ) 
 Subagents stay visible, and their work state links to the request that started them. ( #8239 , #8250 , #8254 , #8256 , #8261 by @JennyMa11 ) 
 Swiping, typing with an input method, keyboard focus, menus and copying behave. ( #8258 by @HEOJUNFO , #8242 , #8259 , #8268 , #8273 , #8283 by @liugedragon ) 
 Settings search works in Turkish, files with the same short path are told apart, Windows files are found by the path you see, and errors in the log stay visible. ( #8243 by @shuhuNB515 , #8238 , #8246 , #8249 , #8253 , #8323 by @liugedragon ) 
 Faster pages. ( #8240 , #8251 , #8318 by @liugedragon , #8252 by @ningy904-debug ) 
 
 Safety 
 
 Other websites can't read the context preview, the hosted viewer blocks recovery reads, and Windows agent detection ignores the current folder. ( #8292 , #8293 , #8297 by @DeryFerd ) 
 The sync service checks sizes, addresses and media before it uses them. ( #8296 , #8300 , #8301 by @DeryFerd ) 
 A live lock in the Wire Gateway is never taken for an abandoned one. ( #8248 ) 
 
 Everything else 
 
 Exports keep sessions in order. ( #8321 by @liugedragon ) 
 Command line: top-of-mind files with a byte order mark, project filters in exports, extra backup arguments and Codex listing times are handled. ( #8255 , #8260 , #8312 , #8315 by @liugedragon ) 
 Edits to CLAUDE.md on Windows land in the right folder across letter case. ( #8302 by @liugedragon ) 
 Setup and the installer follow cmem.ai's wording about cards. ( #8311 , #8317 ) 
 Cleaner internals and steadier tests. ( #8294 , #8295 by @DeryFerd , #8278 by @hyofeng , #8276 ) 
 
 Already in 17.21.0, credited here 
 These four fixes were merged just before the 17.21.0 tag and ship in it. 
 
 Asking what was used before something puts the earlier choice first, and a number that was corrected later ranks behind its correction. ( #8233 by @junnhwan , who also reported it in #8232 , #8235 by @Screddyice ) 
 The viewer groups repeated prompts that differ only in letter case or accent encoding. ( #8236 by @liugedragon ) 
 My Work shows a subagent as active from its latest tool call. ( #8234 by @JennyMa11 )

</details>
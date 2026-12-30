---
id: inbox_ffc934bf
date: 2026-12-29
source_ref: "[[00-inbox/2026-12-29/0340-latent-space-the-future-of-computing-is-a-conversatio-5b05]]"
title: "The Future of Computing Is a Conversation — Kwindla Hultman Kramer, Deepgram"
url: https://latent.space/p/dailygram/
source: latent-space
published_at: 2026-12-29T21:57:06+00:00
fetched_at: 2026-12-30T03:44:58.742681+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "語音 AI 的關鍵是回應夠快、夠像真人對話，而不只是答案正確。 **Why** 打電話的人得乾等第一個字，即使模型很準，延遲太久體驗也差。 **What** Latent Space 訪談 Daily 共同創辦人、現任 Deepgram 開源負責人 Kwindla Hultman Kramer。他圍繞 AI Engineer World's Fair 的會議 concierge 做了語音基準測試，目標是 95 百分位的首個答案 token 在 1.5 秒內，部分最準確的模型達不到。節目主題還包括 Daily 加入 Deepgram、用 Pipecat 建構對話、語音 agent 無法像 coding agent 那樣暫停壓縮 context，以及背景噪音下逐字稿正常但使用者可能聽不到答案。"
key_points:
  - "基準目標：95 百分位的首個答案 token 在 1.5 秒內，部分最準確的模型未達標"
  - "語音 agent 不能像 coding agent 那樣暫停做 context compaction，通話中途無法停下"
  - "章節涵蓋 speech-to-speech 與 pipeline 比較、Pipecat、Apriel Voice，以及獨立的 Pipecat Foundation"
tags: [voice-agents, deepgram, pipecat, latency, podcast]
topics: [engineering.inference, engineering.evals, agents.frameworks]
importance: 3
novelty: 3
insight_quality: 3
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## The Future of Computing Is a Conversation — Kwindla Hultman Kramer, Deepgram

語音 AI 的關鍵是回應夠快、夠像真人對話，而不只是答案正確。

**Why** 打電話的人得乾等第一個字，即使模型很準，延遲太久體驗也差。

**What** Latent Space 訪談 Daily 共同創辦人、現任 Deepgram 開源負責人 Kwindla Hultman Kramer。他圍繞 AI Engineer World's Fair 的會議 concierge 做了語音基準測試，目標是 95 百分位的首個答案 token 在 1.5 秒內，部分最準確的模型達不到。節目主題還包括 Daily 加入 Deepgram、用 Pipecat 建構對話、語音 agent 無法像 coding agent 那樣暫停壓縮 context，以及背景噪音下逐字稿正常但使用者可能聽不到答案。

### 重點
- 基準目標：95 百分位的首個答案 token 在 1.5 秒內，部分最準確的模型未達標
- 語音 agent 不能像 coding agent 那樣暫停做 context compaction，通話中途無法停下
- 章節涵蓋 speech-to-speech 與 pipeline 比較、Pipecat、Apriel Voice，以及獨立的 Pipecat Foundation

**原文：** [latent-space](https://latent.space/p/dailygram/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

You ask a conference concierge which talk to go to next. It finds the right session and gives you the right room number. How long did you spend listening to dead air? Kwindla Hultman Kramer, co-founder of Daily and Head of Open Source at Deepgram, built a voice benchmark around the AI Engineer World’s Fair concierge. His target is a first answer token within 1.5 seconds at the 95th percentile. Some of the most accurate models miss it. And the caller still has to wait for the first word of audio. Three moments to listen for 
 31:48 Which model would you pick if you sorted the leaderboard by time to first answer? 
 46:00 A coding agent can pause to compact its context. What happens if you stop a phone call mid-sentence? 
 1:07:24 An ambulance passes. The transcript looks fine. Did the caller hear the answer? 
 Kwindla’s benchmark · His AI Engineer talk · Daily’s announcement In the intro, watch Skydive play 2048 and revisit our DevDay conversation with Ari Weinstein . Our sponsor · GiveDirectly sends cash directly to people living in poverty. Chapters 00:00 Skydive plays 2048 02:30 Ari Weinstein at DevDay 03:45 Kwindla’s demos 05:42 GiveDirectly 06:32 Why people bet against video calls 07:27 Daily joins Deepgram 11:06 What a global network buys you 14:44 Customer support finds a use for voice 19:44 How long can a caller wait? 22:15 Building a conversation in Pipecat 25:54 Why GPT-4.1 stuck around 27:43 Speech-to-speech versus a pipeline 31:48 The AI Engineer concierge benchmark 37:12 What disappears from a transcript? 40:50 Two founders from the same YC batch 43:47 What the early web got right 46:00 Why voice agents can’t stop to compact 47:04 Kwindla’s five software primitives 50:55 When a simulated caller gets it wrong 55:13 The Newton, the PalmPilot and the iPhone 57:49 How to train for interruptions 1:06:23 Getting the first sentence out 1:07:24 An ambulance goes by mid-call 1:11:20 Inside Apriel Voice 1:13:12 An independent Pipecat Foundation

</details>
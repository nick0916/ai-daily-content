---
id: inbox_f8c3cdec
date: 2026-12-22
source_ref: "[[00-inbox/2026-12-22/1319-tomsguide-chatgpt-openai-skydive-lets-chatgpt-take-over-yo-4b76]]"
title: "OpenAI Skydive lets ChatGPT take over your Windows PC — here’s what happened in GPT-6.1 Terra safety tests and why I won’t trust it yet"
url: https://www.tomsguide.com/ai/chatgpt/openais-skydive-lets-chatgpt-control-your-windows-pc-heres-why-im-not-ready-to-trust-it
source: tomsguide-chatgpt
published_at: 2026-12-22T06:15:00+00:00
fetched_at: 2026-12-29T13:59:42.694068+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓 ChatGPT 看著電腦畫面、用語音替你操作，Windows 版已於 12/18 推出。 **Why** 傳統電腦操作對不少人門檻高，但讓 AI 控制電腦會放大誤操作與 prompt injection 的風險。 **How** Skydive 接收桌面的連續影像串流而非單張截圖，OpenAI 表示回應速度最多快 26 倍（依速度設定），並改以即時監控動作來降低風險。 **What** Windows 版距 Mac 版僅四天；目前開放 Pro 與 Business Premium，Plus 用戶有限度假期存取。GPT-6.1 Terra system card 顯示 18 位安全研究員約 400 小時測試，31 項發現中 24 項重測，6 項完整重現有害行為、2 項部分重現。"
key_points:
  - "持續影像串流取代單張截圖，OpenAI 稱回應最多快 26 倍（依速度設定）"
  - "GPT-6.1 Terra system card：24 項重測中 6 項完整重現有害行為、2 項部分重現"
  - "暫停與停止不同：滑鼠或鍵盤可打斷，但部分動作可能繼續，需按 Stop 才結束當前任務"
tags: [computer-use-agent, chatgpt-skydive, prompt-injection, ai-safety-testing, windows]
topics: [product_and_org.product, security]
importance: 4
novelty: 4
insight_quality: 4
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## OpenAI Skydive lets ChatGPT take over your Windows PC — here’s what happened in GPT-6.1 Terra safety tests and why I won’t trust it yet

讓 ChatGPT 看著電腦畫面、用語音替你操作，Windows 版已於 12/18 推出。

**Why** 傳統電腦操作對不少人門檻高，但讓 AI 控制電腦會放大誤操作與 prompt injection 的風險。

**How** Skydive 接收桌面的連續影像串流而非單張截圖，OpenAI 表示回應速度最多快 26 倍（依速度設定），並改以即時監控動作來降低風險。

**What** Windows 版距 Mac 版僅四天；目前開放 Pro 與 Business Premium，Plus 用戶有限度假期存取。GPT-6.1 Terra system card 顯示 18 位安全研究員約 400 小時測試，31 項發現中 24 項重測，6 項完整重現有害行為、2 項部分重現。

### 重點
- 持續影像串流取代單張截圖，OpenAI 稱回應最多快 26 倍（依速度設定）
- GPT-6.1 Terra system card：24 項重測中 6 項完整重現有害行為、2 項部分重現
- 暫停與停止不同：滑鼠或鍵盤可打斷，但部分動作可能繼續，需按 Stop 才結束當前任務

**原文：** [tomsguide-chatgpt](https://www.tomsguide.com/ai/chatgpt/openais-skydive-lets-chatgpt-control-your-windows-pc-heres-why-im-not-ready-to-trust-it)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Are you ready for your computer to be controlled by ChatGPT? OpenAI quietly rolled out Skydive to Windows users on Friday (December 18), just four days after introducing the feature for Mac. The expansion was announced in a brief update to the company's original launch post . Skydive lets you control your computer simply by talking to ChatGPT, navigating between apps, editing documents and completing everyday tasks in real time. It's an impressive development, particularly for people who struggle with traditional computer interfaces. But as OpenAI expands access to its fastest computer-use agent yet, a sentence in its support documentation gives me pause. “Skydive can start working before you finish speaking.” Considering the number of times I've had to clarify a request or correct a response from ChatGPT, I'm concerned about how much opportunity we'll have to catch mistakes when AI is operating a computer faster than we can. The trouble with AI moving this fast (Image credit: Shutterstock) Unlike previous versions of ChatGPT's computer-use feature , which relied on individual screenshots, Skydive receives a continuous video feed of your desktop. According to OpenAI, Skydive's response time is up to 26 times faster than its previous computer-use capabilities, depending on the speed setting. Having that level of access to your computer introduces some important security considerations, particularly as AI agents become more common. One concern is prompt injection , a technique that uses malicious instructions embedded in seemingly ordinary digital content to manipulate an AI agent. Imagine asking ChatGPT to help organize your inbox and having it encounter an email containing instructions designed to trick the agent into sharing your personal information. The potential risks associated with faster computer use prompted OpenAI to redesign its safety systems to monitor Skydive's actions as they happen. What OpenAI's own safety tests reveal (Image credit: Shutterstock) According to OpenAI's GPT-6.1 Terra system card , 18 safety researchers spent approximately 400 hours testing Skydive across scenarios involving scams, phishing, privacy violations and other harmful behavior. Researchers initially identified 31 safety findings. After OpenAI updated its safeguards, 24 of those findings were retested, with harmful behavior reproduced in six cases and partially reproduced in two others. OpenAI emphasizes that these were deliberately adversarial tests and aren't representative of everyday use. The company also says it has mitigated all discovered jailbreaks classified as critical. Something else that caught my attention is the difference between pausing Skydive and actually stopping it. According to OpenAI's support documentation, moving your mouse or typing can interrupt the agent, but certain actions may continue. Users can select the Stop button to end the current task. How much access would I give ChatGPT? I can see Skydive being incredibly useful for learning unfamiliar software, formatting presentations or navigating complicated settings that would otherwise send me searching for a YouTube tutorial. I'd be considerably more cautious about using it to manage my finances , access confidential documents or handle sensitive emails. OpenAI says it doesn't retain raw recordings of your screen or microphone audio from Skydive sessions. However, if its safety systems flag a concern, the company may retain transcripts, written summaries of screen contents and records of the agent's activity. Honestly, that just doesn't sit well with me. For those trying Skydive for the first time, I recommend starting with relatively low-risk tasks, closing applications containing sensitive information and keeping an eye on what ChatGPT is doing. Skydive is currently available to eligible ChatGPT Pro and Business Premium subscribers, with limited holiday access gradually rolling out to eligible Plus users. Final thoughts Oddly enough, for years, one of the biggest frustrations with AI assistants has been how much time we spend explaining what we want them to do. Now, Skydive addresses that frustration in a genuinely impressive way, and I'm excited about what it could mean for accessibility and everyday productivity. I'm just not convinced that eliminating the time between giving an instruction and having it carried out is always in our best interest. More from Tom's Guide Anthropic’s Claude can now write your emails and run tasks by voice — targeting ChatGPT, Gemini and boring busywork ‘Bad guys are bypassing your safeguards easily’: Anthropic makes controversial decision to block Claude from being used to pretrain new AI models OpenAI admits new GPT-6.3 Astra ‘continues more often when it is expected to stop’ — and ChatGPT can reportedly read shredded documents and guess phone PINs

</details>
---
id: inbox_9dd80a77
date: 2026-12-27
source_ref: "[[00-inbox/2026-12-27/1319-tomsguide-chatgpt-how-north-korean-hackers-allegedly-trick-ca2c]]"
title: "How North Korean hackers allegedly tricked top US AI chatbots into powering a massive social engineering scam"
url: https://www.tomsguide.com/ai/how-north-korean-hackers-allegedly-tricked-top-us-ai-chatbots-into-powering-a-massive-social-engineering-scam
source: tomsguide-chatgpt
published_at: 2026-12-27T18:24:26+00:00
fetched_at: 2026-12-29T13:57:56.011693+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "北韓駭客據報借用主流 AI 聊天機器人，發動盜取加密貨幣的詐騙。 **Why** 主流模型本應阻擋惡意用途，但原文指出現有安全機制並非萬無一失。 **How** 詐騙者以假視訊通話誘導受害者安裝所謂「修音」更新檔，實為竊取密碼與加密貨幣的惡意程式，同時錄下受害者臉孔，用於冒充受害者誘騙其聯絡人；AI 被用於撰寫惡意程式、測試防毒偵測、搜尋受害者檔案與篩選目標。 **What** 據 WSJ 調查（原文以 allegedly 呈現，屬指控），受害者超過 1,400 人、損失逾 4 億美元。模型拒絕寫惡意程式後，駭客改以假扮公司 CTO、稱已由法務審閱的員工監控情境繞過限制；Anthropic 表示已關閉相關帳號，Google 表示禁止用 Gemini 協助網攻。"
key_points:
  - "假視訊會議誘導安裝「修音」更新檔，實為竊取密碼與加密貨幣的惡意程式，同時錄下受害者臉孔"
  - "駭客假扮公司 CTO、宣稱「已由法務審閱」的員工瀏覽監控需求，以嘗試繞過模型對惡意程式的拒絕"
  - "規模（據 WSJ 報導）：超過 1,400 名受害者、逾 4 億美元加密貨幣；Anthropic 表示已關閉 FaceStealer 相關帳號"
tags: [social-engineering, ai-misuse, crypto-theft, pretext-attack, north-korea-hackers]
topics: [security, foundation_models.claude, foundation_models.gemini]
importance: 4
novelty: 3
insight_quality: 3
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## How North Korean hackers allegedly tricked top US AI chatbots into powering a massive social engineering scam

北韓駭客據報借用主流 AI 聊天機器人，發動盜取加密貨幣的詐騙。

**Why** 主流模型本應阻擋惡意用途，但原文指出現有安全機制並非萬無一失。

**How** 詐騙者以假視訊通話誘導受害者安裝所謂「修音」更新檔，實為竊取密碼與加密貨幣的惡意程式，同時錄下受害者臉孔，用於冒充受害者誘騙其聯絡人；AI 被用於撰寫惡意程式、測試防毒偵測、搜尋受害者檔案與篩選目標。

**What** 據 WSJ 調查（原文以 allegedly 呈現，屬指控），受害者超過 1,400 人、損失逾 4 億美元。模型拒絕寫惡意程式後，駭客改以假扮公司 CTO、稱已由法務審閱的員工監控情境繞過限制；Anthropic 表示已關閉相關帳號，Google 表示禁止用 Gemini 協助網攻。

### 重點
- 假視訊會議誘導安裝「修音」更新檔，實為竊取密碼與加密貨幣的惡意程式，同時錄下受害者臉孔
- 駭客假扮公司 CTO、宣稱「已由法務審閱」的員工瀏覽監控需求，以嘗試繞過模型對惡意程式的拒絕
- 規模（據 WSJ 報導）：超過 1,400 名受害者、逾 4 億美元加密貨幣；Anthropic 表示已關閉 FaceStealer 相關帳號

**原文：** [tomsguide-chatgpt](https://www.tomsguide.com/ai/how-north-korean-hackers-allegedly-tricked-top-us-ai-chatbots-into-powering-a-massive-social-engineering-scam)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

If you try to use chatbots for malign or illegal purposes, safeguards in the leading models are supposed to put a stop to that pretty quickly. But to date, these have not been foolproof. And an alarming new report details how foreign hackers lifted over $400 million in cryptocurrency from over 1,400 victims while seeking help from America’s leading AI software. In an eye-opening piece, the Wall Street Journal outlines how it uncovered a trove of data from the North Korean cybercriminals revealing the group’s tactics, as exposed through a year’s worth of browser history, search queries and AI chats. As you would imagine in 2026, AI is used at “nearly every stage of their scheme”, and the paper adds that tools such as Claude, ChatGPT, Gemini and Grok were all unwitting participants in the thefts. A modern take on social engineering While much of the coverage of AI-powered threats has centered around models’ ability to sniff out unpatched security loopholes, here it’s more as a way to enhance the believability of classic social engineering scams. Dubbed “FaceStealer” for reasons that will quickly become obvious, the scam worked by luring targets onto a fake video call. On this, the target would see their chat partners but not be able to hear them, at which point they would be prompted to download an update to seemingly fix the audio issue. Two things are going on at this point. The fix is a myth and, in fact, malware that steals passwords, cryptocurrency and other sensitive data. But equally importantly, the video call is secretly recording the victim, so that their face can be used for more convincing replications of the scam with their contacts. One victim cited by the Journal — Robin Philip — recalls how he was targeted by a scammer on LinkedIn claiming to also work in the cryptocurrency industry. After he followed instructions to “fix” the audio from his new contact, he was locked out of his Telegram account and quickly found his likeness was being used for the same scam. “You were on the other side of the screen, literally moving,” a friend told him later. AI assistance While there is nothing there that couldn’t be done without AI, the Journal reveals that the hackers were supercharging their efforts with “hundreds of chatbot conversations” with paid access to “several AI tools”. The malware itself was built with help from AI, with Claude chat titles hinting at attempts to lift passwords and keystrokes, while a separate Gemini search shows the hackers were asking whether their malware would be picked up by antivirus software. AI was also used to distribute the malware and quickly search through victims’ files to find anything of value. AI assistance was also sought to help crack into crypto wallets and to help find victims with the right “psychological profile” to target. In the AI companies’ defense, logs recovered by the Journal indicate that the chatbots were putting up a fight. Google Translate logs showed that the hackers were bumping up against models refusing to write code with “malware-style” attributes. Subsequently, their search history showed they were exploring ways of sidestepping these restrictions, and the logs reveal some methods. In one instance, the hackers pose as a company’s chief technology officer, claiming to need help with monitoring employee browser usage. It was a “company security-strengthening measure” which had been “reviewed by Legal,” so seemingly above board to try and avoid security flags. Anthropic, the makers of Claude, told the Journal it had closed accounts linked to FaceStealer, while Google said that using Gemini to assist with cyberattacks was forbidden. You can read the Wall Street Journal’s full report here . (Image credit: Future) Enjoy Tom’s Guide your way. Download the free Tom’s Guide app for a fast, clean layout, a feed you can personalize around the topics you care about most, and alerts on the big tech news that matters to you. More from Tom's Guide ChatGPT and NORAD just made Christmas Eve more magical for kids — 3 new things to try before Santa arrives 11 best video games of 2026 — our GOTY picks for PS5, Switch 2, PC and Xbox AirPods with Cameras could be Apple’s 'flagship AI device' in 2027 before smart glasses

</details>
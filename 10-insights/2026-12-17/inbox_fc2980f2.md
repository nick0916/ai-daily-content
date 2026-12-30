---
id: inbox_fc2980f2
date: 2026-12-17
source_ref: "[[00-inbox/2026-12-17/1319-tomsguide-chatgpt-lost-your-iphone-on-silent-chatgpt-showe-01a4]]"
title: "Lost your iPhone on silent? ChatGPT showed me a clever text trick to force it to ring"
url: https://www.tomsguide.com/ai/lost-your-iphone-on-silent-chatgpt-showed-me-a-clever-text-trick-to-force-it-to-ring
source: tomsguide-chatgpt
published_at: 2026-12-17T06:30:00+00:00
fetched_at: 2026-12-29T13:59:42.704913+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用 iPhone 捷徑設定「收到特定暗號簡訊即解除靜音並拉高鈴聲」，方便找到靜音中的手機。 **Why** iPhone 長時間靜音時難以靠聲音找到，需要事先設定的快速方法。 **How** 建立「訊息包含暗號」的自動化並選「立即執行」，依序設定「設定靜音模式：關閉」與「設定音量」（媒體選鈴聲、100%），朋友先傳暗號再撥電話。 **What** 作者測試流程為手機靜音、鎖定後放另一房間，傳暗號後撥打電話；若未設定，可到 iCloud.com/find 選擇「播放音效」，即使靜音也會響。"
key_points:
  - "捷徑路徑：自動化 → 訊息 → 訊息包含暗號（例如 couch rescue 7429），選「立即執行」"
  - "動作設定：「設定靜音模式」為關閉；「設定音量」媒體選「鈴聲」並設為 100%"
  - "未設定時可用 iCloud.com/find 的「播放音效」；需 iPhone 支援 Set Silent Mode 動作"
tags: [ios-shortcuts, find-my-iphone, ios-automation, chatgpt-tips]
topics: [product_and_org.adoption]
importance: 2
novelty: 2
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## Lost your iPhone on silent? ChatGPT showed me a clever text trick to force it to ring

用 iPhone 捷徑設定「收到特定暗號簡訊即解除靜音並拉高鈴聲」，方便找到靜音中的手機。

**Why** iPhone 長時間靜音時難以靠聲音找到，需要事先設定的快速方法。

**How** 建立「訊息包含暗號」的自動化並選「立即執行」，依序設定「設定靜音模式：關閉」與「設定音量」（媒體選鈴聲、100%），朋友先傳暗號再撥電話。

**What** 作者測試流程為手機靜音、鎖定後放另一房間，傳暗號後撥打電話；若未設定，可到 iCloud.com/find 選擇「播放音效」，即使靜音也會響。

### 重點
- 捷徑路徑：自動化 → 訊息 → 訊息包含暗號（例如 couch rescue 7429），選「立即執行」
- 動作設定：「設定靜音模式」為關閉；「設定音量」媒體選「鈴聲」並設為 100%
- 未設定時可用 iCloud.com/find 的「播放音效」；需 iPhone 支援 Set Silent Mode 動作

**原文：** [tomsguide-chatgpt](https://www.tomsguide.com/ai/lost-your-iphone-on-silent-chatgpt-showed-me-a-clever-text-trick-to-force-it-to-ring)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

You know your iPhone is somewhere in the house, but when someone calls it, all you can do is tell everyone to be quiet so you can listen for a buzz. We've all been there and if your phone spends most of its time in Silent Mode, there’s a way to make that search a little easier. I asked ChatGPT how to help me in this situation, and it pointed to Apple’s Shortcuts app, you can set up an automation that turns off Silent Mode and raises the ringtone volume when your iPhone receives a text containing a phrase you’ve chosen. A friend texts the phrase first, then calls so you can hear where the phone is. You’ll need an iPhone that supports the Set Silent Mode action. If yours has a physical Ring/Silent switch, you can still use Apple’s Find My to play a sound while the phone is on silent as long as you are on the same Family Sharing Group. If not, follow these instructions. 1. Pick a phrase that turns off Silent Mode (Image credit: Future) Open Shortcuts , tap Automation , then tap the plus sign and choose Message . Under Message Contains , enter something a friend is unlikely to text by accident, like “couch rescue 7429.” Use your own phrase and share it with whoever usually helps you look for your phone. Leave Sender blank if you want the phrase to work from any number. If you only want a particular person to be able to trigger it, select them under Sender . Shortcuts will then check both who sent the message and whether it contains your phrase. 2. Set it to run automatically (Image credit: Future) Select Run Immediately so the automation can start without you having to approve it on the phone you’re looking for. If you see Notify When Run , you can switch it off. Tap Next , then choose New Blank Automation if prompted. 3. Turn off Silent Mode and raise the ringer volume (Image credit: Future) Search for Set Silent Mode , add it and set it to Off . Then add Set Volume . Tap Media in that action and change it to Ringtone so you’re adjusting how loudly calls ring. Set the volume to 100% if you want to hear it from another room, then tap Done . 4. Test it with the phone locked (Image credit: Shutterstock) Put your iPhone on silent, lock it and leave it in another room. Have someone text the phrase, wait a few seconds and then call. The text triggers the automation. The call gives you something to listen for. If you use Do Not Disturb or another Focus, check whether it allows calls from the person helping you. If your phone is already missing and you haven’t set this up, go to iCloud.com/find , select your iPhone and choose Play Sound . It works even if the phone is on silent. If the phone is offline, Find My queues the sound until it reconnects. The takeaway This trick has been a real lifesaver for me as I'm often losing my phone around the house. I know I can't be the only one! And what I really like about this trick is that ChatGPT found a solution for something I never knew. One of my favorite things about AI is the way it can solve problems with a single prompt, "How can I find my phone when it's on silent?" There are so many ways to implement AI into our daily lives to solve problems big and small. This one has already proved to be a real time saver for me. If you give it try, let me know what you think in the comments. More from Tom's Guide ChatGPT just added a feature nobody asked for — and I'd turn it off immediately Antigravity vs. GPT-6.3 Astra: I put both new AI builders through 5 real-world tests Anthropic caught its AI trying to hide its thoughts — by inventing its own language

</details>
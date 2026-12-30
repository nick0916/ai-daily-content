---
id: inbox_52ea9d97
date: 2026-12-29
source_ref: "[[00-inbox/2026-12-29/0342-hackernews-show-hn-kanti-tts-254kb-cpu-only-open-so-a35f]]"
title: "Show HN: Kanti TTS – 254KB CPU-Only, Open-Source Neural TTS Model"
url: https://kantiai.com/
source: hackernews
published_at: 2026-12-29T14:34:56+00:00
fetched_at: 2026-12-30T03:46:47.243087+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "把神經網路語音合成壓到 254KB，不用 GPU 也能在微控制器上念出英文。 **Why** 團隊起初是想實驗能否讓微型神經 TTS 跑在 ESP-8266 上，結果音質出乎意料，於是繼續推進。 **How** 模型為純 C99、無記憶體配置、輸出 24 kHz，針對常用詞彙的清晰度優化；體積已含引擎、字典與規則，網站版在使用者裝置端處理音訊，無 telemetry。 **What** Kanti TTS 開源系列先釋出兩個預覽版：Kanti Tiny 為 254 KB（259,878 bytes），Kanti Small 為 5.4 MB（5,678,184 bytes，仍在訓練，預計數日內釋出 open weights）。目前僅支援英文單一聲線，可嵌入 ESP32-C3、Raspberry Pi、低階手機、穿戴裝置、玩具、家電、醫療裝置等；程式碼在 github.com/kantiai/kanti-tts，權重在 Hugging Face 的 kantiml/kanti-tiny。"
key_points:
  - "Kanti Tiny 254 KB（259,878 bytes）、Kanti Small 5.4 MB（5,678,184 bytes，訓練中），大小已含引擎、字典與規則"
  - "純 C99、無記憶體配置、24 kHz 輸出、不需 GPU；網站版在本機處理音訊且無 telemetry"
  - "目前僅英文單一聲線；團隊稱數日內陸續推出 Small 的 open weights 與其他聲線、語言"
tags: [tts, tiny-model, edge-ai, open-source, embedded]
topics: [foundation_models.open_weights, engineering.inference]
importance: 3
novelty: 4
insight_quality: 3
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## Show HN: Kanti TTS – 254KB CPU-Only, Open-Source Neural TTS Model

把神經網路語音合成壓到 254KB，不用 GPU 也能在微控制器上念出英文。

**Why** 團隊起初是想實驗能否讓微型神經 TTS 跑在 ESP-8266 上，結果音質出乎意料，於是繼續推進。

**How** 模型為純 C99、無記憶體配置、輸出 24 kHz，針對常用詞彙的清晰度優化；體積已含引擎、字典與規則，網站版在使用者裝置端處理音訊，無 telemetry。

**What** Kanti TTS 開源系列先釋出兩個預覽版：Kanti Tiny 為 254 KB（259,878 bytes），Kanti Small 為 5.4 MB（5,678,184 bytes，仍在訓練，預計數日內釋出 open weights）。目前僅支援英文單一聲線，可嵌入 ESP32-C3、Raspberry Pi、低階手機、穿戴裝置、玩具、家電、醫療裝置等；程式碼在 github.com/kantiai/kanti-tts，權重在 Hugging Face 的 kantiml/kanti-tiny。

### 重點
- Kanti Tiny 254 KB（259,878 bytes）、Kanti Small 5.4 MB（5,678,184 bytes，訓練中），大小已含引擎、字典與規則
- 純 C99、無記憶體配置、24 kHz 輸出、不需 GPU；網站版在本機處理音訊且無 telemetry
- 目前僅英文單一聲線；團隊稱數日內陸續推出 Small 的 open weights 與其他聲線、語言

**原文：** [hackernews](https://kantiai.com/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Kanti TTS is an open-source series of extremely small neural text-to-speech models that are optimized for clean and high quality speech of commonly used words. We are excited to launch preview of two of our models: Kanti Tiny (254 KB: 259,878 bytes) and Kanti Small (5.4 MB: 5,678,184 bytes, still in training and constantly improving. Free to try in the website and we will be launching it with open weights in the coming days.) The size includes the engine, dictionary and rules. Kanti models have no memory allocation, plain C99, 24 kHz output. You can try both models on our website (processes the audio on your own device, no telemetry). This release supports English text-to-speech application in one voice, and can be embedded and run literally anywhere (ESP32-C3, Raspberry Pi, Low-End Smartphones, Wearables, Toys, Browsers, Home Appliances, Alarms, Intercoms, Medical Devices etc). No GPU required. We are working on new tiny models with different voices and different languages too and will be launching them over the coming days! We'd love your feedback. We started working on this as a fun experiment wondering if we can get a tiny neural TTS model working on an ESP-8266, we were impressed ourselves by the quality of output we can get out of such a tiny sized model, and kept going full steam ahead! Github: https://github.com/kantiai/kanti-tts 
Hugging Face: https://huggingface.co/kantiml/kanti-tiny

</details>
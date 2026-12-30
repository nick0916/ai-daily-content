---
id: inbox_67a9b78a
date: 2026-12-12
source_ref: "[[00-inbox/2026-12-12/1319-playpcesor-ai-gpt-6-3-astra-chatgpt-work-8ac6]]"
title: "GPT-6.3 Astra 實測:在 ChatGPT Work 網頁版直接「讀」影片,保留旁白重做吸睛動畫"
url: https://www.playpcesor.com/2026/12/gpt-6-3-astra-video-understanding-animation.html
source: playpcesor-ai
published_at: 2026-12-12T21:45:44.791000+08:00
fetched_at: 2026-12-29T13:46:51.285305+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "上傳一支影片，AI 能直接看懂動作與聲音，保留原旁白並在雲端重做成動畫版。 **Why** 以往影片分析靠語音轉錄與擷取單張畫面，無法掌握動作與聲音的對應；影片製作也常需本機工具。 **How** GPT-6.3 Astra 直接理解影片中的連續動作與聲音，並驅動 ChatGPT Work 背後的雲端虛擬主機剪輯，整個流程在網頁端完成。 **What** OpenAI 推出 GPT-6.3 Astra（Plus 以上陸續開放），支援單檔 512 MB 影片上傳。作者以 Ultra 等級重製影片約 30 分鐘完成，耗掉 Pro 100 美金方案每週額度約 3%，對比先前用 GPT-6.2 Astra 高推理在 Codex 做影片約 10%（個人單次經驗）；官方稱相同條件下用量約為 6.2 的三倍。"
key_points:
  - "GPT-6.3 Astra 新增直接理解影片動作與聲音，單檔上限 512 MB"
  - "Ultra 等級重製影片約 30 分鐘，耗 Pro 100 美金方案週額度約 3%，對比 6.2 約 10%（單次個人經驗）"
  - "官方說明 Plus、Pro、Business 在 Standard 速度下，用量約為 6.2 Astra 的三倍"
tags: [gpt-6-3-astra, video-understanding, chatgpt-work, video-generation, usage-quota]
topics: [foundation_models.gpt, product_and_org.product]
importance: 4
novelty: 4
insight_quality: 3
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## GPT-6.3 Astra 實測:在 ChatGPT Work 網頁版直接「讀」影片,保留旁白重做吸睛動畫

上傳一支影片，AI 能直接看懂動作與聲音，保留原旁白並在雲端重做成動畫版。

**Why** 以往影片分析靠語音轉錄與擷取單張畫面，無法掌握動作與聲音的對應；影片製作也常需本機工具。

**How** GPT-6.3 Astra 直接理解影片中的連續動作與聲音，並驅動 ChatGPT Work 背後的雲端虛擬主機剪輯，整個流程在網頁端完成。

**What** OpenAI 推出 GPT-6.3 Astra（Plus 以上陸續開放），支援單檔 512 MB 影片上傳。作者以 Ultra 等級重製影片約 30 分鐘完成，耗掉 Pro 100 美金方案每週額度約 3%，對比先前用 GPT-6.2 Astra 高推理在 Codex 做影片約 10%（個人單次經驗）；官方稱相同條件下用量約為 6.2 的三倍。

### 重點
- GPT-6.3 Astra 新增直接理解影片動作與聲音，單檔上限 512 MB
- Ultra 等級重製影片約 30 分鐘，耗 Pro 100 美金方案週額度約 3%，對比 6.2 約 10%（單次個人經驗）
- 官方說明 Plus、Pro、Business 在 Standard 速度下，用量約為 6.2 Astra 的三倍

**原文：** [playpcesor-ai](https://www.playpcesor.com/2026/12/gpt-6-3-astra-video-understanding-animation.html)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

我之前用 AI 製作影片,大多是在電腦端的 Codex,搭配本機安裝的工具完成(參考: 不用打開剪輯軟體,用 Codex AI 把一篇文章自動做成圖文動畫教學影片 )。這次 OpenAI 推出 GPT-6.3 Astra,我想試試看: 能不能直接在 ChatGPT Work 網頁端,讓 AI 先理解既有影片,保留旁白,再重新設計成另一種動畫風格? 目前 OpenAI 針對 Plus 以上帳戶,陸續在 ChatGPT 網頁端的 Work 工作模式、 Codex 中推出 GPT-6.3 Astra 模型。 這次的 GPT-6.3 Astra 模型除了基本能力的提升外,還有一個很具體的新功能:「可以更聰明的直接看懂影片內容」 。我可以上傳 MP4 等影片檔案, GPT-6.3 Astra 能解讀影片中的連續動作與操作畫面的意義。根據 OpenAI 的 GPT-6.3 Astra 公告 ,這次新增的是直接理解聲音與影片動作的能力。以前的模型已經能透過語音轉錄、擷取個別畫面等工具分析影片;新版則能進一步掌握動作、聲音,以及兩者的對應。 以及 GPT-6.3 Astra 在「影片創造」上的能力又比 6.2 版進一步加強。 在 GPT-6.2 Astra 時就已經可以用程式與動畫工具製作動態影片。 6.3 則進一步強化影片理解、畫面設計與修正能力 。 這讓我想做一個測試:「上傳我原版電腦操作影片、讓 GPT-6.3 Astra 分析影片內容、保留我的原本聲音旁白、但是重做成動畫版的畫面」。 這個測試我直接在 ChatGPT Work 網頁端完成,不用安裝任何軟體,全部雲端處理。我開啟一個新的 Work 對話,選擇 GPT-6.3 Astra,並使用帳號目前可選的 Ultra 最高推理等級,測試下面這個流程。 這篇文章跟大家分享我的初步體驗。 這是我提供的原版影片: https://www.youtube.com/watch?v=aF-L6jjlcVg 延伸閱讀: ChatGPT Dot 解決了什麼工作流程問題?使用兩個月後我目前的日常應用 這是 GPT-6.3 Astra 改造後變成的動畫版(我刻意要求做得比較短,像是廣告說明): https://www.youtube.com/watch?v=3ZN5B04rld8 這是另外一個測試的不同版本: 
 https://www.youtube.com/watch?v=I7jNA0s1zrQ 
 
 一、從我的 Dot 原始影片出發,直接上傳影片到 ChatGPT 網頁端 我先在 ChatGPT 網頁端開啟「工作 Work 」模式。 接著,我上傳已有旁白的 Dot 解說影片 MP4,讓 GPT-6.3 Astra 解讀影片內容。我要求: 影片的旁白配音與講解內容保留,但要把原本的電腦操作畫面,重新設計成擬真廣告風格的動畫。 我使用的指令如下: 開始一個新任務,根據附件這個影片版本,尤其要直接使用這個版本的旁白配音,製作一個同樣內容但不同風格的動畫影片,一步一步設計,推翻前面的畫面設計風格,也不使用附檔錄製的畫面,而是根據你技術選擇另外一個擬真廣告風格的影片製作方式,整部影片的畫面設計方式要 100% 和前面版本不同,但是旁白配音的聲音檔、講解內容則完全一致,但可以剪輯成更精簡更有吸引力的版本,完成新版動畫影片。 其實我不知道這種動畫應該怎麼做,所以我放手讓 GPT-6.3 Astra 選擇它可以運用的技術,思考怎麼把影片做出來。 目前官方說法是支援單檔 512 MB 的影片上傳與解讀 。 二, GPT-6.3 Astra 開始解讀影片內容,提供設計風格建議 接著下,當 GPT-6.3 Astra 開始工作後,確實看到她開始直接解讀影片的流程。 一段時間後,他解讀出了完整影片內容 ,並根據我的要求,挑選了一些動畫風格,準備開始製作。 然後 GPT-6.3 Astra 就開始驅動 Work 背後的雲端虛擬主機,進行影片的剪輯製作, 這些全部都可以在雲端進行。 大約 30 分鐘左右,新的影片就製作完成了!實際影片如文章開頭所示。 整個過程沒有動用我在本機電腦的剪輯軟體,也不用我另外安裝工具或處理設定。 我在網頁交代需求, 讓 Work 在雲端執行 ,我只要下載完成的影片。 \ 三、GPT-6.3 Astra 的初體驗:在網頁完成,效果更好,用量也比較省 除了完成影片,這次讓我有感的還有用量。 我當時查看額度, 這一輪用 GPT-6.3 Astra 的 Ultra 等級解讀與重製影片 ,大約消耗了 100 美金 Pro 帳號 3% 的每週額度 。根據我之前用 Codex 製作影片的經驗, 使用 GPT-6.2 Astra 的高推理等級跑完整段影片製作,可能會消耗 10%的每週額度 。 當然,這只是我的個人單次經驗。 官方目前對「約節省三倍用量」的說明 是:Plus、Pro,以及包含 Work/Codex 用量的 Business 帳戶,在相同方案與 Standard 速度下, 使用 GPT-6.3 Astra 可得到約為 6.2 Astra 三倍的用量 。 對我來說,這次有三個直接的感受: 用量確實比 6.2 Astra 更省 上傳的影片還可以接著拿來分析與重製 而且我原本在本機 Codex 進行的影片工作,也能在 Work 網頁對話中直接雲端完成。 當然,如果要做更多旁白設計、AI 模擬聲音,或上架 YouTube 等後續工作,仍要使用本機 Codex 流程進行才能更精細。 延伸閱讀: 我用 Codex 把原創文章變成教學影片:AI 剪輯、做動畫,還能模擬我的聲音配音 如果手上沒有現成的教學影片,也可以看看我怎麼 讓 GPT-6.3 Astra 為基隆港 3D 網站剪出 30 秒宣傳影片 ,把開船、飛行和年代切換的畫面串起來。 這篇先分享這個初步經驗。如果你的 Work 已經可以選擇 GPT-6.3 Astra,並且能使用影片理解功能,也可以拿一段自己的影片試試看:保留已經確定的內容,交代想調整的畫面,再看看它最後能否做出讓人驚豔的影片成果。 大家好,我是電腦玩物站長 Esor ,歡迎參考我的系列課程與書籍: 2026/8 最新線上課程,歡迎支持 :《 工作流改造術(知識衛星) 》 大人學最新 AI 課程 : 用 AI 提升工作效率的實戰工作坊 2026/1 最新著作上市,歡迎支持 :《 高效職場生存法圖解 》 著作:《 防彈筆記法 》 訂閱追蹤 podcast 節目: 「 高效人生商學院 」( Apple podcast 訂閱 ) 訂閱「 電腦玩物電子報 」,不定期出刊。 我的電子郵件是 esorhjy@gmail.com ,如果你有任何關於筆記術、時間管理、提升工作效率的問題,歡迎寫信跟我討論。 (歡迎社群分享。但全文轉載請來信詢問,禁止修改上述內文,禁止商業使用,並且必須註明來自電腦玩物原創作者 esor huang 異塵行者,及附上原文連結: GPT-6.3 Astra 實測:在 ChatGPT Work 網頁版直接「讀」影片,保留旁白重做吸睛動畫 )

</details>
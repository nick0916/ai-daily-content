---
id: inbox_a2ddd97f
date: 2026-12-30
source_ref: "[[00-inbox/.../inbox_a2ddd97f]]"
title: "v18.3.1"
url: https://github.com/thedotmack/claude-mem/releases/tag/v18.3.1
source: claude-mem-releases
published_at: 2026-12-30T22:58:44+00:00
fetched_at: 2026-12-31T00:35:24.098613+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓 Claude-Mem 在連不到 GitHub 時仍能完成安裝。 **Why** Claude-Mem 需要 Bun，但 Bun 原本只從 GitHub 下載，原文提到這些下載在中國常無法連線。 **How** 下載卡住 30 秒後，安裝器改從 Bun 自己的 npm 套件取得同一建置版本，並在開啟前驗證。 **What** v18.3.1 另修正 Windows 上安全軟體鎖住新檔案導致安裝中斷的問題（#8584）；GitHub 連不上時程式碼搜尋會暫時關閉，可之後執行 npx claude-mem repair 補上。"
key_points:
  - "GitHub 無法連線時，安裝器改從 Bun 的 npm 套件取得同一版本並驗證，下載卡住 30 秒後切換（#8584）"
  - "Windows 上安全軟體佔住新檔案不再中斷安裝，原文提到此問題在南韓與巴西較常見"
  - "GitHub 連不上時程式碼搜尋暫時關閉，可之後執行 npx claude-mem repair 補上"
tags: [claude-mem, installer, windows, bun, release-notes]
topics: [agents.coding_agents]
importance: 2
novelty: 2
insight_quality: 3
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## v18.3.1

讓 Claude-Mem 在連不到 GitHub 時仍能完成安裝。

**Why** Claude-Mem 需要 Bun，但 Bun 原本只從 GitHub 下載，原文提到這些下載在中國常無法連線。

**How** 下載卡住 30 秒後，安裝器改從 Bun 自己的 npm 套件取得同一建置版本，並在開啟前驗證。

**What** v18.3.1 另修正 Windows 上安全軟體鎖住新檔案導致安裝中斷的問題（#8584）；GitHub 連不上時程式碼搜尋會暫時關閉，可之後執行 npx claude-mem repair 補上。

### 重點
- GitHub 無法連線時，安裝器改從 Bun 的 npm 套件取得同一版本並驗證，下載卡住 30 秒後切換（#8584）
- Windows 上安全軟體佔住新檔案不再中斷安裝，原文提到此問題在南韓與巴西較常見
- GitHub 連不上時程式碼搜尋暫時關閉，可之後執行 npx claude-mem repair 補上

**原文：** [claude-mem-releases](https://github.com/thedotmack/claude-mem/releases/tag/v18.3.1)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

# v18.3.1

More installs finish 
 
 Where GitHub can't be reached, the install now finishes. Claude-Mem needs Bun, and Bun came only from GitHub's download servers, which often don't answer in China. When that download never arrives, the installer gets the same build from Bun's own npm package, through the npm registry you already use, and checks it before opening it. A download that is stuck gives way after 30 seconds. ( #8584 ) 
 On Windows, a security program that holds the new file no longer stops the install. This happened most in South Korea and Brazil. ( #8584 ) 
 While GitHub can't be reached, code search stays off, and the installer tells you how to add it later with npx claude-mem repair .

</details>
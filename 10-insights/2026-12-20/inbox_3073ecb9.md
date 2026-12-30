---
id: inbox_3073ecb9
date: 2026-12-20
source_ref: "[[00-inbox/2026-12-20/1319-tomsguide-chatgpt-chatgpt-is-quietly-tagging-the-links-you-51fd]]"
title: "ChatGPT is quietly tagging the links you share — here's how to stop it"
url: https://www.tomsguide.com/ai/chatgpt/chatgpt-is-quietly-tagging-the-links-you-share-heres-how-to-stop-it
source: tomsguide-chatgpt
published_at: 2026-12-20T05:30:00+00:00
fetched_at: 2026-12-29T13:59:42.699023+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "ChatGPT 分享的連結會自動加上 utm_source=chatgpt.com 追蹤參數，可用提示詞或瀏覽器功能移除。 **Why** 這個參數會把連結來源標記為 ChatGPT，分享時也會連帶傳給接收方與網站。 **How** UTM 是網站用來辨識流量來源的參數；ChatGPT 即使連結指向其他網站也會加上此標記。 **What** 作者建議要求 ChatGPT 以 plain-text code block 回傳 URL 並移除 UTM 參數，但不要直接要求清除可點擊連結的參數，因平台顯示時仍可能加上標記；也可寫入 Custom Instructions 常態化。Firefox 內建 Copy Clean Link 可移除已知追蹤參數。"
key_points:
  - "範例：example.com/article?utm_source=chatgpt.com 與 example.com/article 指向同一頁"
  - "提示詞要點：以 plain-text code block 回傳 URL，移除 utm_source=chatgpt.com 並保留必要參數"
  - "作者指出這不是專門的追蹤退出設定，仍需檢查可點擊連結"
tags: [utm-tracking, chatgpt-links, privacy, custom-instructions]
topics: [product_and_org.product]
importance: 2
novelty: 2
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## ChatGPT is quietly tagging the links you share — here's how to stop it

ChatGPT 分享的連結會自動加上 utm_source=chatgpt.com 追蹤參數，可用提示詞或瀏覽器功能移除。

**Why** 這個參數會把連結來源標記為 ChatGPT，分享時也會連帶傳給接收方與網站。

**How** UTM 是網站用來辨識流量來源的參數；ChatGPT 即使連結指向其他網站也會加上此標記。

**What** 作者建議要求 ChatGPT 以 plain-text code block 回傳 URL 並移除 UTM 參數，但不要直接要求清除可點擊連結的參數，因平台顯示時仍可能加上標記；也可寫入 Custom Instructions 常態化。Firefox 內建 Copy Clean Link 可移除已知追蹤參數。

### 重點
- 範例：example.com/article?utm_source=chatgpt.com 與 example.com/article 指向同一頁
- 提示詞要點：以 plain-text code block 回傳 URL，移除 utm_source=chatgpt.com 並保留必要參數
- 作者指出這不是專門的追蹤退出設定，仍需檢查可點擊連結

**原文：** [tomsguide-chatgpt](https://www.tomsguide.com/ai/chatgpt/chatgpt-is-quietly-tagging-the-links-you-share-heres-how-to-stop-it)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

If you've ever used ChatGPT to do reserach or "as Google," you may have noticed that it unapologetically adds "chatgpt.com" to every URL it shares. Unlike Claude or Gemini, ChatGPT does this without fail (and without warning). And while it's completely fine in most cases to use ChatGPT as a research assistant , that extra ChatGPT callout might have a bad connotation, especially in classroom or professional settings. Even when the link points to a completely different website, ChatGPT adds utm_source=chatgpt.com to the address, saturating the original source. It's easy to miss, particularly if you're copying a document full of hyperlinks or sharing an article with someone. And while the link itself still works, you're also passing along information about where it came from. Fortunately, there are a few ways to get around this without having to manually edit every link ChatGPT gives you. Why ChatGPT adds its name to your links (Image credit: Future) The extra text is what's known as a UTM tracking parameter. Websites and marketing teams have used these parameters for years to identify where their visitors are coming from. According to Google Analytics , the utm_source parameter identifies the source responsible for referring traffic to a website. In this case, ChatGPT is helping website owners identify visitors referred by its chatbot. Here's what that looks like. Link with tracking: https://example.com/article?utm_source=chatgpt.com Clean link: https://example.com/article Both addresses lead to the same page. The added text doesn't contain your name or the contents of your conversation, but it does identify ChatGPT as the attributed source of the link. The information can also travel with the URL when you copy it into an email, document or social media post, potentially attributing subsequent visits to ChatGPT. How to get ChatGPT to give you clean links (Image credit: Shutterstock) The simplest workaround is to ask ChatGPT to provide URLs as plain text inside a code block rather than as clickable hyperlinks. Try this prompt the next time you're asking ChatGPT to research something. Return all source URLs in a plain-text code block. Remove all UTM tracking parameters, including utm_source=chatgpt.com. Preserve any parameters required for the links to work. It's really important that you don't simply ask ChatGPT to exclude tracking parameters from clickable links because the platform can append the tag when displaying the response. Other frustrated users have raised the same issue on OpenAI's community forum , requesting a dedicated setting to disable the feature. Make clean links a standing instruction If you're regularly using ChatGPT for research, you can add the prompt to your Custom Instructions so you don't have to type it every time. Open ChatGPT and go to Settings . Select Personalization . Open Custom Instructions . Paste the prompt above into your instructions and save your changes. ChatGPT will then have a standing instruction to provide clean URLs. Just remember that this isn't a dedicated tracking opt-out setting, so you'll still want to check clickable links. Your browser can help, too (Image credit: Shutterstock) If you're a Firefox user, there's a built-in feature called Copy Clean Link that removes recognized tracking parameters from URLs. Simply right-click a hyperlink or an address in your browser's address bar and select the option before pasting it into your document. You don't need to install an additional browser extension. You can also manually remove utm_source=chatgpt.com from an address, but be careful not to delete other parameters that a website may need to display the correct page. Bottom line I understand why OpenAI wants websites to recognize the traffic ChatGPT sends their way, particularly as more people turn to AI chatbots instead of traditional search engines. However, I'd like the option to copy and share a link exactly as it appears on the original website without having to give ChatGPT special instructions or clean it up myself. A simple toggle in ChatGPT's settings would solve the annoyance altogether. More from Tom's Guide Anthropic’s Claude can now write your emails and run tasks by voice — targeting ChatGPT, Gemini and boring busywork ChatGPT wants $100 a month to control your Mac with Skydive — Google just made a Gemini version for free OpenAI admits new GPT-6.3 Astra ‘continues more often when it is expected to stop’ — and ChatGPT can reportedly read shredded documents and guess phone PINs

</details>
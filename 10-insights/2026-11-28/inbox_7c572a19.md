---
id: inbox_7c572a19
date: 2026-11-28
source_ref: "[[00-inbox/2026-11-28/0258-medium-tag-llm-my-gpts-perplexity-more-than-doubled-it-0a59]]"
title: "My GPT’s Perplexity More Than Doubled. It Still Predicted Shakespeare Better per Byte."
url: https://medium.com/@bainamndidaliwa/my-gpts-perplexity-more-than-doubled-it-still-predicted-shakespeare-better-per-byte-3867c6f18e22?source=rss------large_language_models-5
source: medium-tag-llm
published_at: 2026-11-28T16:45:01+00:00
fetched_at: 2026-11-29T03:13:17.231096+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用每 byte 計算的 perplexity 比較模型，結果可以和依 token 計算時相反。 **Why** 不同 tokenizer 切分文字的方式不同，直接比較 token 級 perplexity 會得出錯誤排名。 **How** 在 Tiny Shakespeare 上以 CPU 跑兩組模型，改用每 byte 的 perplexity 比較。 **What** 文章指出 GPT 模型的 perplexity 翻倍後，按每 byte 計仍比另一模型更能預測莎士比亞文本；節錄在結論處截斷。"
key_points:
  - "實驗在 Tiny Shakespeare 資料集上以 CPU 進行，共兩次執行"
  - "原文指出 tokenizer 變更可能逆轉 benchmark 排名，即使兩模型分數相同"
  - "GPT perplexity 翻倍後，每 byte 比較仍勝出，顯示單位選擇會改變結論"
tags: [perplexity, tokenizer, evals, tiny-shakespeare]
topics: [engineering.evals]
importance: 2
novelty: 3
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## My GPT’s Perplexity More Than Doubled. It Still Predicted Shakespeare Better per Byte.

用每 byte 計算的 perplexity 比較模型，結果可以和依 token 計算時相反。

**Why** 不同 tokenizer 切分文字的方式不同，直接比較 token 級 perplexity 會得出錯誤排名。

**How** 在 Tiny Shakespeare 上以 CPU 跑兩組模型，改用每 byte 的 perplexity 比較。

**What** 文章指出 GPT 模型的 perplexity 翻倍後，按每 byte 計仍比另一模型更能預測莎士比亞文本；節錄在結論處截斷。

### 重點
- 實驗在 Tiny Shakespeare 資料集上以 CPU 進行，共兩次執行
- 原文指出 tokenizer 變更可能逆轉 benchmark 排名，即使兩模型分數相同
- GPT perplexity 翻倍後，每 byte 比較仍勝出，顯示單位選擇會改變結論

**原文：** [medium-tag-llm](https://medium.com/@bainamndidaliwa/my-gpts-perplexity-more-than-doubled-it-still-predicted-shakespeare-better-per-byte-3867c6f18e22?source=rss------large_language_models-5)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Two CPU runs on Tiny Shakespeare show how a change of tokenizer can reverse a benchmark ranking, even when both models score exactly the... Continue reading on Medium »

</details>
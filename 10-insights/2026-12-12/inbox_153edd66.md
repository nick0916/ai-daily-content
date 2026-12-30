---
id: inbox_153edd66
date: 2026-12-12
source_ref: "[[00-inbox/2026-12-12/1319-sebastian-raschka-how-us-and-chinese-llms-build-on-each-ot-efbb]]"
title: "How US and Chinese LLMs Build on Each Other"
url: https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on
source: sebastian-raschka
published_at: 2026-12-12T12:21:28+00:00
fetched_at: 2026-12-29T13:37:16.815175+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "盤點美國與中國開放權重 LLM 在架構元件上如何互相借用，一個元件一個元件追溯來源。 **Why** 作者認為美國開放權重模型離不開中國模型，反之亦然，閉源模型也受惠於開放權重模型，所以想逐一分析雙方的貢獻。 **How** 以時間線圖標示架構點子的流向：實線代表後來的團隊在技術報告中引用或明確記載使用該元件，虛線代表兩個模型出現相同點子但查不到直接關聯；文中只談架構元件，不談訓練技巧。 **What** 以 RoPE 為第一個案例：RoFormer 論文作者全部隸屬深圳 Zhuiyi Technology，LLaMA 論文明確引用，是圖上第一條中國到美國的箭頭。作者指出如今幾乎所有 transformer LLM 都用 RoPE，據他所知唯一不用的知名架構是 Inkling 2 Small（用 learned relative-position bias）。全文約九千字，另涵蓋歐洲模型，其餘元件內容在截斷處之後。"
key_points:
  - "實線＝後者引用或在技術報告記載使用該元件；虛線＝相同點子但無法確認直接關聯，例如 Primer 與 Kimi Linear 都對 Q/K/V 做 short convolution"
  - "RoPE 由 RoFormer（深圳 Zhuiyi Technology）提出，LLaMA 論文明確引用，是第一條中國到美國的箭頭"
  - "作者所知唯一不用 RoPE 的知名 transformer LLM 是 Inkling 2 Small（learned relative-position bias）；Xiaomi 的 MiMo-V2-Flash 引用 Longformer 的 sliding-window attention"
tags: [open-weight, llm-architecture, rope, us-china, sebastian-raschka]
topics: [foundation_models.open_weights, engineering.architecture]
importance: 3
novelty: 3
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## How US and Chinese LLMs Build on Each Other

盤點美國與中國開放權重 LLM 在架構元件上如何互相借用，一個元件一個元件追溯來源。

**Why** 作者認為美國開放權重模型離不開中國模型，反之亦然，閉源模型也受惠於開放權重模型，所以想逐一分析雙方的貢獻。

**How** 以時間線圖標示架構點子的流向：實線代表後來的團隊在技術報告中引用或明確記載使用該元件，虛線代表兩個模型出現相同點子但查不到直接關聯；文中只談架構元件，不談訓練技巧。

**What** 以 RoPE 為第一個案例：RoFormer 論文作者全部隸屬深圳 Zhuiyi Technology，LLaMA 論文明確引用，是圖上第一條中國到美國的箭頭。作者指出如今幾乎所有 transformer LLM 都用 RoPE，據他所知唯一不用的知名架構是 Inkling 2 Small（用 learned relative-position bias）。全文約九千字，另涵蓋歐洲模型，其餘元件內容在截斷處之後。

### 重點
- 實線＝後者引用或在技術報告記載使用該元件；虛線＝相同點子但無法確認直接關聯，例如 Primer 與 Kimi Linear 都對 Q/K/V 做 short convolution
- RoPE 由 RoFormer（深圳 Zhuiyi Technology）提出，LLaMA 論文明確引用，是第一條中國到美國的箭頭
- 作者所知唯一不用 RoPE 的知名 transformer LLM 是 Inkling 2 Small（learned relative-position bias）；Xiaomi 的 MiMo-V2-Flash 引用 Longformer 的 sliding-window attention

**原文：** [sebastian-raschka](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

In a short Note on Substack, I recently wrote that US open-weight models wouldn’t be this good without Chinese open-weight models and vice versa. And proprietary models wouldn’t be this good (and cheap) without open-weight models. In this article, I wanted to follow up on this post and analyze the contributions from each side in a bit more detail, one component at a time. Figure 1. A timeline of architectural ideas shared by US and Chinese labs. Updated from my original chart . (Note that many people reached out asking about European models, and they are covered later in this article as well.) Another point worth mentioning is that both the figure and the article focus on architectural components. I left out training techniques for two reasons. First, most labs don’t share their training techniques, so it would be harder to give proper credit and figure out how many models currently use each technique. Second, at approximately nine thousand words, this article is already one of the longest articles on my blog, and training techniques deserve a separate article (maybe some time in the future). Before we begin, I’d like to clarify a few things about the figure above. A solid arrow means the later team cited the earlier work or documented using the component explicitly in their technical report. I used dotted lines where I found the same idea in two models but couldn’t establish a direct connection. For example, Primer and Kimi Linear both apply short convolutions to the queries, keys, and values. The Kimi Linear authors actually cite Gated DeltaNet for this (see Section 4). The solid arrow from Longformer to MiMo-V2-Flash indicates that Xiaomi cites Longformer for sliding-window attention. The connections are not exhaustive. For instance, I tried to focus on drawing the connections from the earliest appearance of a component or design on one side (in either a paper or an open-weight model) to the other side. However, the plots below show how common these components are among the models in my LLM Architecture Gallery . In the following sections, I will discuss each concept and connection in a bit more detail. 1. Rotary position embeddings (RoPE) Let’s start from the top and briefly cover RoPE. I think it’s fair to skip the original transformer design and the first GPT architecture itself, since I’ve covered them many times before. (For a detailed discussion of the original GPT architecture, my book Build a Large Language Model (From Scratch) might be the best place to start.) Technically, the looped transformer design comes a bit earlier on the timeline, as shown in the figure below, but since looped transformers were a niche topic in 2018 and have only recently gained popularity, we will revisit them later in Section 13. Figure 2. RoPE from RoFormer to LLaMA. My previous article, Understanding Positional Embeddings in Modern LLMs , covered RoPE and the relevant background in detail (about 10,000 words). So, I hope you will forgive me if I keep the explanation short here. RoPE, in short, is about adding explicit positional information into the attention mechanism. Suppose one token is at position 5 and (as query) looks back at a token at position 2. Now, let’s add 3 tokens at the beginning (e.g., think adding a system prompt). We are then at position 8 looking back at position 5. In both cases, the two tokens are 3 positions apart (8 - 5 = 5 - 2 = 3). In other words, the relative distance is the same one that enters the attention score via RoPE. Figure 3. Where MiniMax-M3 applies RoPE. From my guide to positional embeddings . Jianlin Su and colleagues, who proposed RoPE in the RoFormer paper back in 2021, applied a rotation to pairs of features in each query and key. How much we rotate a given pair depends on the position of the token. And each pair has its own rotation rate. The original LLaMA paper explicitly credits RoFormer for this idea and design. That’s the first China-to-US arrow in the chart, where it shows a US lab adopting a method from China for an open-weight model (all authors of the RoFormer paper were affiliated with Zhuiyi Technology Co., Ltd. in Shenzhen). (For completeness, EleutherAI’s GPT-NeoX-20B already used RoPE in 2022, before LLaMA came out.) Today, almost every transformer-based LLM uses RoPE (see my LLM Architecture Gallery if you want to inspect them). Instead of providing a large list of all the architectures that include it, let’s try the inverse: As far as I know, the only notable transformer-based LLM architecture that is NOT using RoPE is Inkling 2 Small , which uses a learned relative-position bias. (See my RoPE article for details.) 
 
 
 Read more

</details>
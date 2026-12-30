---
id: inbox_18868af1
date: 2026-12-22
source_ref: "[[00-inbox/2026-12-22/1320-lobsters-ai-tufazip-learning-to-compress-a-billion-b-7a3b]]"
title: "tufazip: Learning to Compress a Billion Bytes of Wikipedia"
url: https://tufalabs.ai/research/tufazip/
source: lobsters-ai
published_at: 2026-12-22T16:25:31-06:00
fetched_at: 2026-12-29T14:06:18.952420+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用神經網路做無損壓縮，在維基百科十億位元組上達到 105.39 MB。 **Why** 固定 tokenization 下，預測下一個 token 與無損壓縮目標相同；LTCB 把解碼器與離線權重都計入大小，因此離線訓練的成本必須被預測增益抵銷。 **How** 以 12 層、163M 參數的 Transformer 為核心，從 34M 參數的離線模型（量化為 4.33 MB）初始化：兩個離線訓練的層複製成 12 層，邊壓縮邊持續學習，解碼端重演相同學習過程，因此完整權重不需傳輸。 **What** 作者 Tufa Labs 提交的 tufazip 在 Large Text Compression Benchmark 排名第 2，是以神經網路作為唯一預測模型的最佳項目；enwik9 壓縮結果為 105,388,353 bytes（含離線權重與解碼器）。"
key_points:
  - "163M 參數 12 層 Transformer，由 34M 離線模型量化為 4.33 MB 初始化；解碼端重演學習，權重不需傳輸"
  - "enwik9 壓縮至 105,388,353 bytes（105.39 MB），含離線權重與解碼器，LTCB 排名第 2"
  - "原文內容在中段被截斷，消融實驗與離線初始化是否划算的結論無法由此確認"
tags: [neural-compression, transformer, lossless-compression, wikipedia, offline-initialization]
topics: [research.training, engineering.inference]
importance: 4
novelty: 4
insight_quality: 4
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## tufazip: Learning to Compress a Billion Bytes of Wikipedia

用神經網路做無損壓縮，在維基百科十億位元組上達到 105.39 MB。

**Why** 固定 tokenization 下，預測下一個 token 與無損壓縮目標相同；LTCB 把解碼器與離線權重都計入大小，因此離線訓練的成本必須被預測增益抵銷。

**How** 以 12 層、163M 參數的 Transformer 為核心，從 34M 參數的離線模型（量化為 4.33 MB）初始化：兩個離線訓練的層複製成 12 層，邊壓縮邊持續學習，解碼端重演相同學習過程，因此完整權重不需傳輸。

**What** 作者 Tufa Labs 提交的 tufazip 在 Large Text Compression Benchmark 排名第 2，是以神經網路作為唯一預測模型的最佳項目；enwik9 壓縮結果為 105,388,353 bytes（含離線權重與解碼器）。

### 重點
- 163M 參數 12 層 Transformer，由 34M 離線模型量化為 4.33 MB 初始化；解碼端重演學習，權重不需傳輸
- enwik9 壓縮至 105,388,353 bytes（105.39 MB），含離線權重與解碼器，LTCB 排名第 2
- 原文內容在中段被截斷，消融實驗與離線初始化是否划算的結論無法由此確認

**原文：** [lobsters-ai](https://tufalabs.ai/research/tufazip/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Summary

Introduction

Tufazip: Learn without transferring the weights (and later offline transfer)

Ablations: What actually helped?

Offline transfer: Can offline trained initialization pay for itself?

Discussion

Acknowledgments

Replay

Vocabulary

Parameters

Our Best Online Run

I took #2 on the Large Text Compression Benchmark , Large Text Compression Benchmark (Matt Mahoney). (at the time of submission: Sept. 7, 2026) a benchmark that has been running for 20+ years, with tufazip , the best-performing entry using a neural network as its sole prediction model. My final result compressed one billion bytes of Wikipedia into 105,388,353 bytes (105.39 MB) , including the offline trained weights and decoder.

The final system uses a 12-layer, 163M-parameter Transformer, initialized from a 34M-parameter offline model quantized to 4.33 MB. Two offline trained layers are copied into twelve independent layers, which continue learning as the file is compressed. The decoder repeats the same learning process, so the full model’s learned weights never need to be transferred.

Codebase: https://github.com/Tufalabs/tufazip Tweet: https://x.com/tufalabs/status/2123350647273631907

What is intelligence? Broadly speaking, intelligence is typically linked to capability of abstraction, logic, reasoning, problem solving, and adaptability; in daily use, we often use it to just mean crystallized intelligence. But it’s not so clear...it’s an age-old question that remains difficult to answer. Let’s look at a few concrete perspectives focused on machine intelligence:

Achieving goals: Shane Legg and Marcus Hutter define intelligence as “an agent’s ability to achieve goals in a wide range of environments.” Universal Intelligence: A Definition of Machine Intelligence (Legg and Hutter, 2007). Here, Legg and Hutter emphasize the breadth of environments the agent can handle and its ability to accomplish tasks within them.

Learning new skills efficiently: François Chollet defines intelligence as skill-acquisition efficiency: how effectively a system turns its prior knowledge and experience into new abilities. On the Measure of Intelligence (Chollet, 2019). Think of picking up an unfamiliar game from a few examples. Learnability is still important but with an additional focus on efficiency.

Finding useful representations: One perspective inspired by Kenneth Stanley’s work is that intelligence depends on finding abstractions that make learning and problem solving easier. Think of discovering a reusable rule that connects several seemingly unrelated problems. Interestingly, Stanley and colleagues argue here that how knowledge is organized inside a system, despite being much more ambiguous to measure, may matter for its ability to generalize and keep learning. Questioning Representational Optimism in Deep Learning: The Fractured Entangled Representation Hypothesis (Kumar, Clune, Lehman, and Stanley, 2025).

Compressing information: Matt Mahoney argues for understanding intelligence through compression: the ability to capture the structure in observations so they can be described more compactly. For text, learning spelling, grammar, and relationships makes the next word more predictable—and predictable information takes fewer bits to encode. From this perspective, compression gives us a concrete way to measure how much structure a system has captured. Rationale for a Large Text Compression Benchmark (Mahoney, 2009), section “Compression is Equivalent to General Intelligence.”

Inspired by the compression perspective, we focus on lossless compression as our task. For text, the connection between prediction and compression is especially direct. If a model assigns probability $p$ to the next token, its ideal encoding cost is $-\log_2 p$ bits. Doubling the probability assigned to the token that actually occurs saves one bit. For a fixed tokenization, next-token prediction and compression have the same objective : the summed cross-entropy loss in bits is exactly the ideal compressed length.

Here, $x_t$ is the token at position $t$ and $x_{<t}$ is the preceding text. Arithmetic coding turns this correspondence into a practical compressor, using the model’s probabilities to encode likely tokens with fewer bits and surprising ones with more. This equivalence is explored in more depth by Delétang and colleagues in Language Modeling Is Compression . Language Modeling Is Compression (Delétang et al., 2023). Learning key parts of language such as spelling, grammar, facts, and relationships all help a model anticipate the text and save bits. Empirically on modern language models, Huang and colleagues find in Compression Represents Intelligence Linearly Compression Represents Intelligence Linearly (Huang et al., 2024). that compression of external text closely correlates with average downstream benchmark performance across the language models they study. Compression on one file is a limited measure of intelligence, but it gives us a concrete way to study how well a model captures structure.

This motivation underlies the Hutter Prize, Prize for Compressing Human Knowledge (Marcus Hutter). which rewards lossless compression of Wikipedia. For this project, I used Matt Mahoney’s Large Text Compression Benchmark 1 and its billion-byte Wikipedia file, enwik9. I also used enwik8, the first 100 million bytes of enwik9, to compare configurations and select candidates for full enwik9 runs. The benchmark task is to represent the entire billion-byte file as compactly as possible losslessly. Under the benchmark’s scoring rules, Rules for the Large Text Compression Benchmark (Matt Mahoney). the score includes the compressed text plus the zipped decoder containing any information needed for decoding. This makes the cost of an offline trained model part of the problem: better predictions must save more space than an offline model adds.

Text compressors exploit structure in different ways. It helps to distinguish transformation, prediction, and coding: a compressor can first transform the text, then estimate probabilities, then encode likely outcomes with fewer bits. The first step might tokenize the text or reorder its sections, while preserving enough information to reconstruct the original text exactly. The second step estimates probabilities for the next symbol, using anything from counts of earlier patterns to a neural network. The last step uses those probabilities to encode the symbols as bits, with an entropy coder such as an arithmetic coder or a Huffman coder. Data Compression Explained (Matt Mahoney), especially the chapters on coding, modeling, and transforms. Let’s take a brief look through major developments in compressors and how they changed these three stages: 1

General-purpose foundations: repeated strings and block sorting. Gzip’s DEFLATE format uses the following for the three roles: LZ77 transforms repeated byte sequences into references to earlier occurrences, symbol frequencies provide a simple probability model, and Huffman coding gives common symbols shorter bit strings. GNU gzip overview and DEFLATE format specification, RFC 1951 (Deutsch, 1996). Bzip2 takes another route at the transformation stage, using the Burrows–Wheeler transform to group bytes with similar surrounding text. Further transforms make this repetition easier to model, and the coding stage also uses Huffman coding. bzip2 manual (Julian Seward), introduction and algorithm references. These methods exploit repetition and byte statistics without needing an English dictionary or grammar.

1980s–2000s: statistical next-character prediction. PPM, introduced by Cleary and Witten in 1984, focuses on prediction: it counts which characters follow previously seen contexts, falling back to shorter contexts for unseen continuations. These counts supply next-character probabilities to the coding stage, which uses arithmetic coding. The predictor adapts as it reads the file. Data Compression Using Adaptive Coding and Partial String Matching (Cleary and Witten, 1984); Mahoney’s PPM explanation describes the context counts and escape mechanism. Here, learning from the input was already key, even though the predictors were statistical tables. 10

2000s: context mixing. The PAQ family expanded the prediction stage to combine models using different clues, including recent bytes, whole words, and long matches. PAQ7 and PAQ8 used neural networks to mix their predictions into a probability for the next bit. The coding stage then used that probability to arithmetic code the actual next bit. The PAQ Data Compression Programs (Matt Mahoney), with model histories in Data Compression Explained . PAQ8h led enwik9 when the Hutter Prize launched in August 2006. 1

2006: text-specific preprocessing was already important. XML-WRT improved the transformation stage: it replaced common words and XML fragments with compact symbols before passing them to a predictor and coder, such as those in PPM. The PAQ8HP entries also used dictionary transforms: words became short codes, while markers preserved capitalization. Some versions grouped dictionary words by grammatical or semantic similarity. These reversible transformations changed what the downstream models had to predict; the coding stage still encoded those symbols using the predicted probabilities. Note the required dictionaries counted toward the compressed size as an offline calculated prior. The benchmark’s XML-WRT and PAQ8HP descriptions document their transforms, dictionary organization, and dictionary-inclusive results.

2014–2019: larger ensembles and LSTM predictors. Byron Knoll’s cmix, first released in 2014, expanded the prediction stage with more predictors and a larger mixing network, while using text preprocessing for transformation. cmix (Byron Knoll), release history and architecture description. It included an LSTM by 2016. In 2017, Knoll’s lstm-compress kept the preprocessing but removed the other predictors, leaving the LSTM to model the sequence. See the cmix and lstm-compress entries in the benchmark , and Knoll’s lstm-compress description . Bellard’s NNCP followed in 2019: a subword preprocessor transformed the text for its larger models, neural networks predicted the resulting symbols, and arithmetic coding encoded them using those probabilities. Lossless Data Compression with Neural Networks (Bellard, 2019).

2021–2023: Transformers and replay. Bellard had tested Transformers in 2019, but they initially compressed worse than his LSTMs. 18 NNCP v2 surpassed cmix on enwik9 in 2021 by strengthening the prediction stage with an improved Transformer and replay: periodically training again on earlier text. Preprocessing still handled transformation, and arithmetic coding used the predictor’s probabilities to encode the symbols. The encoder and decoder repeated the same learning, so the learned weights did not need to be transferred. NNCP v2: Lossless Data Compression with Transformer (Bellard, 2021). By 2023, NNCP v3.2 reached 107.26 MB, including its decoder bundle. 1

2026: hybrid systems and automated research. Recent entries combine elaborate transformations with hybrid predictors that mix compact neural models and statistical models. fx2-cmix-transformer uses a 6M-parameter, offline trained Transformer with four-bit weights alongside PPMd and context mixing, retaining text preprocessing and arithmetic coding. fx2-cmix-transformer writeup (Vladimir Ivanov, 2026). cmix-neif combines a Transformer, an online LSTM, and statistical models in its prediction stage, while improving transformation through changes to article ordering and metadata handling. cmix-neif description (Marcus Wölk, 2026). Alongside these entries, automated research is emerging: an enwik8 collaboration uses autonomous LLM agents to explore transformations and predictors, run experiments, and share results. Compression supplies a concrete score for this research loop: propose a change, measure its effect, and iterate. Compressio

[... truncated for safety ...]

</details>
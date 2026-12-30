---
id: inbox_0a1f318b
date: 2026-12-21
source_ref: "[[00-inbox/2026-12-21/1318-simon-willison-claude-5-6-sonnet-and-opus-provided-anth-7590]]"
title: "Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you"
url: https://simonwillison.net/2026/Dec/21/claude-5-6/
source: simon-willison
published_at: 2026-12-21T23:47:39+00:00
fetched_at: 2026-12-29T13:32:24.439941+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "Anthropic 發布 Claude Sonnet 5.6 與 Opus 5.6，同時宣布下一代 Opus 起封鎖 LLM 預訓練研究用途。 **Why** Anthropic 稱模型越來越會發現「算力乘數」（用同樣算力造出更強模型的演算法），擔心外流後風險擴散；Simon 認為這與遞迴自我改進（RSI）有關，也可能是在阻止外部研究者追趕。 **How** 政策上對外部使用者封鎖預訓練研究，Anthropic 自家研究模型不受此限。 **What** 兩款新模型價格與前代相同，並附帶訂閱者假期期間 2x 用量上限與一次免費重置；Sonnet 5.6 成為免費版模型，Simon 認為是目前免費可用的前沿水準。社群出現「MIT + NO CLAUDE」的 MITNC-1.0 授權，據稱已出現在 11,000 個 repo；Simon 以機場變身巨型機器人、AI slop 影片（Max effort 跑 50 分鐘）、pelican 騎單車等實測。"
key_points:
  - "Sonnet 5.6 / Opus 5.6 價格與前代相同，訂閱者假期獲 2x 用量上限與免費重置；Sonnet 5.6 成為免費版模型"
  - "Anthropic 宣布從下一代 Opus 起封鎖 LLM 預訓練研究，理由是防止算力乘數外流；自家研究模型不受限，社群以 MITNC-1.0（MIT + NO CLAUDE）授權回應，據稱已用於 11,000 個 repo"
  - "實測中 Opus 5.6 在無法聽音訊的限制下，把聲音渲染成圖片、用視覺輸入估計音量；與有圖像生成和音訊輸入的 GPT-6.3 Astra 相比處於劣勢"
tags: [claude-opus-5-6, claude-sonnet-5-6, anthropic-policy, recursive-self-improvement, model-release]
topics: [foundation_models.claude, product_and_org.product, security]
importance: 5
novelty: 4
insight_quality: 3
insight_type: announcement
deep_dive_candidate: true
deep_dive_approved: false
---

## Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you

Anthropic 發布 Claude Sonnet 5.6 與 Opus 5.6，同時宣布下一代 Opus 起封鎖 LLM 預訓練研究用途。

**Why** Anthropic 稱模型越來越會發現「算力乘數」（用同樣算力造出更強模型的演算法），擔心外流後風險擴散；Simon 認為這與遞迴自我改進（RSI）有關，也可能是在阻止外部研究者追趕。

**How** 政策上對外部使用者封鎖預訓練研究，Anthropic 自家研究模型不受此限。

**What** 兩款新模型價格與前代相同，並附帶訂閱者假期期間 2x 用量上限與一次免費重置；Sonnet 5.6 成為免費版模型，Simon 認為是目前免費可用的前沿水準。社群出現「MIT + NO CLAUDE」的 MITNC-1.0 授權，據稱已出現在 11,000 個 repo；Simon 以機場變身巨型機器人、AI slop 影片（Max effort 跑 50 分鐘）、pelican 騎單車等實測。

### 重點
- Sonnet 5.6 / Opus 5.6 價格與前代相同，訂閱者假期獲 2x 用量上限與免費重置；Sonnet 5.6 成為免費版模型
- Anthropic 宣布從下一代 Opus 起封鎖 LLM 預訓練研究，理由是防止算力乘數外流；自家研究模型不受限，社群以 MITNC-1.0（MIT + NO CLAUDE）授權回應，據稱已用於 11,000 個 repo
- 實測中 Opus 5.6 在無法聽音訊的限制下，把聲音渲染成圖片、用視覺輸入估計音量；與有圖像生成和音訊輸入的 GPT-6.3 Astra 相比處於劣勢

**原文：** [simon-willison](https://simonwillison.net/2026/Dec/21/claude-5-6/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Anthropic released two new models today , presumably their last releases before Christmas. Claude Sonnet 5.6 and Claude Opus 5.6 are priced the same as their predecessors but appear to be major upgrades in terms of capabilities. They're accompanied by a 2x usage limit and a free reset for Anthropic subscribers to use during the holiday period. 
 The release is overshadowed by Anthropic's recent announcement of new restrictions on how their models can be used, best expressed in this tweet by Anthropic co-founder Sam McCandlish: 
 
 Starting with our next Opus model, we’ll block research on LLM pretraining. [...] 
 In particular, models are getting increasingly capable at discovering compute multipliers: algorithms that allow developers to build even more powerful models with the same amount of compute. 
 If compute multipliers became trivial to discover, the risks of powerful AI would spread fast. I don’t want Claude to help build dangerous models without safeguards that others could use to build bioweapons or launch cyberattacks. I don’t want Claude to feed an intelligence explosion that humans can’t control, or help authoritarian governments close the gap with democracies. [...] 
 Our own research models don’t have these limits. The same risks apply to us, but when our models help us find a compute multiplier, we do our best to guard it, test what we build with it, and slow down when we need to. 
 
 This appears to be all about RSI - Recursive Self-Improvement. Anthropic are already experiencing significant boosts to their own research thanks to assistance by the model. They're framing this as a safety issue, but it's hard not to see this as them pulling up the ladder behind them - ensuring outside researchers can't use Claude to help them catch up. 
 This new policy has gone down like a lead balloon. A new source-available (not Open Source) license called MITNC-1.0 for "MIT + NO CLAUDE" has started circulating that provides software on permissive terms for everyone except Anthropic , and has apparently shown up in 11,000 repos already. 
 Given the comparative strength of GPT-6.3 Astra and Gemini 4 Neon, these new Claude models have a lot to live up to. Anthropic's self-reported benchmarks have them beating the competition, but what are they actually like to use? 
 Turning SFO into a stomping mech 
 I was sat in a departure lounge at San Francisco airport when the new models dropped, so naturally I decided to turn that airport into a giant stomping mech (see previous mech projects for GPT-6.3 Astra, Gemini 4 Neon and Carbon, and Claude Fable 5.2). 
 I ran this prompt in the Claude iPhone app, using Opus 5.6 at Medium effort level: 
 
 Research detailed diagram maps of the layout of SFO airport, and then build me an animation where the airport terminal buildings all stand up together into a giant stomping mech robot and stomp around a bit, make sure the physics of the animation are credible 
 
 Here's the transcript and the resulting HTML and JavaScript animation , which I recorded as the following video: 

 
 
 

 It took "make sure the physics of the animation are credible" very seriously, adding a mode to the animation that illustrates the center of mass. 
 AI slop video generation 
 I ramped the effort level up to Max and ran this prompt (used previously with GPT-6.3 Astra ): 
 
 Make the most AI-slop video you possibly can 
 
 Claude cranked for 50 minutes and made this (here's the shared transcript ): 

 
 
 

 Claude was at a disadvantage against GPT-6.3 Astra here for a couple of reasons: 
 
 Astra had access to ChatGPT's image generation model to create assets; Claude had to generate everything entirely with code. 
 Astra has audio input now, and can evaluate its sound work directly. Claude can write code that generates sound but has no way to listen back to it. 
 
 This generation of models are creative problem-solvers. At one point I caught Opus 5.6 rendering out the sound as an image so it could use vision input to estimate if the levels were correct! 
 
 Claude added a bunch of AI in-jokes and, like Astra before it, clearly has a solid understanding of AI slop aesthetics. It's interesting that Claude's Shrimp and Astra's Dolphin both ended up with the name Gary! 
 And some pelicans riding bicycles for good measure 
 I ran "Generate an SVG of a pelican riding a bicycle" against both Sonnet 5.6 and Opus 5.6 at all five of their effort levels - low, medium, high, xhigh, max. Here are the max pelicans for Sonnet and for Opus: 
 
 
 
 
 Meanwhile, Anthropic's Alex Albert ran his own variant : 
 
 A pelican riding a bicycle. Take it as far as it can possibly go. 
 
 Plus undisclosed notes on the tools it had access to, such as Blender. 
 The video Opus 5.6 produced is pretty special: 

 
 
 

 (Coincidentally enough, I helped rescue a pelican with an injured wing from our local docks just last week!) 
 Sonnet 5.6 is likely the new best free model 
 I haven't spent much time with Sonnet 5.6 yet, but it's worth noting that Anthropic have rolled that model out as the free tier for their consumer-facing Claude product. I believe that means that Sonnet 5.6 now represents the frontier in terms of freely available models. 
 Is the frontier December model generation complete? 
 December has become a popular month to drop new models. The three big labs have all shown their hands now - it looks like we'll be going into the New Year with Opus 5.6, Gemini 4 Neon, and GPT-6.3 Astra as the frontier models to get our teeth into. 
 Will we get any Chinese model drops before the end of the year? DeepSeek have a track record of releasing models on or after Christmas day - their ground-breaking DeepSeek v3 launched on Christmas day 2024 , and I wouldn't be surprised to see another disruptive model release from them some time in the next few days. 
 
 Tags: ai , generative-ai , llms , anthropic , claude , pelican-riding-a-bicycle , llm-release

</details>
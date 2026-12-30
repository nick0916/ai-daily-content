---
id: inbox_2e4addab
date: 2026-12-18
source_ref: "[[00-inbox/2026-12-18/1320-lobsters-ai-a-cascaded-approach-to-duplex-problems-1756]]"
title: "A Cascaded Approach to Duplex Problems"
url: https://avartha.ai/blog/cascaded-approach-to-duplex/
source: lobsters-ai
published_at: 2026-12-18T17:29:52-06:00
fetched_at: 2026-12-29T14:07:14.755729+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "讓語音代理保有級聯架構的可控性，同時具備全雙工的自然對話節奏。 **Why** Speech-to-speech 模型對話自然但難以客製與稽核；級聯架構可控，卻受延遲限制，難以即時處理插話與轉折。 **How** 以快速推論降低延遲，將推理與互動解耦，讓事件驅動與持續處理混合運作，並以對話分叉（conversation forking）平行執行。 **What** Avartha 的 Ava 是以開源權重模型建構的級聯全雙工語音代理；原文稱其在 Sierra 的 τ-voice v2 基準上位於 Pareto 前緣，兼顧任務完成率與對話動態。"
key_points:
  - "核心主張：全雙工是「能力」而非「架構」，快速推論下級聯仍可達到接近的對話動態，同時保留可觀測性"
  - "原文指出 LLM 是級聯中最昂貴的環節，外部供應商 P50 TTFT 常見 1–2 秒，而整條管線理想上應低於 1.2 秒"
  - "Ava 將推理與互動解耦，並透過對話分叉平行執行，宣稱在 τ-voice v2 的 Pareto 前緣"
tags: [voice-agent, full-duplex, cascaded-architecture, low-latency-inference, open-weights]
topics: [engineering.architecture, engineering.inference, agents.frameworks]
importance: 3
novelty: 4
insight_quality: 4
insight_type: framework
deep_dive_candidate: false
deep_dive_approved: false
---

## A Cascaded Approach to Duplex Problems

讓語音代理保有級聯架構的可控性，同時具備全雙工的自然對話節奏。

**Why** Speech-to-speech 模型對話自然但難以客製與稽核；級聯架構可控，卻受延遲限制，難以即時處理插話與轉折。

**How** 以快速推論降低延遲，將推理與互動解耦，讓事件驅動與持續處理混合運作，並以對話分叉（conversation forking）平行執行。

**What** Avartha 的 Ava 是以開源權重模型建構的級聯全雙工語音代理；原文稱其在 Sierra 的 τ-voice v2 基準上位於 Pareto 前緣，兼顧任務完成率與對話動態。

### 重點
- 核心主張：全雙工是「能力」而非「架構」，快速推論下級聯仍可達到接近的對話動態，同時保留可觀測性
- 原文指出 LLM 是級聯中最昂貴的環節，外部供應商 P50 TTFT 常見 1–2 秒，而整條管線理想上應低於 1.2 秒
- Ava 將推理與互動解耦，並透過對話分叉平行執行，宣稱在 τ-voice v2 的 Pareto 前緣

**原文：** [lobsters-ai](https://avartha.ai/blog/cascaded-approach-to-duplex/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Anatomy of a traditional cascaded voice agent

The Rise of Interaction Models

Reliability of Cascade with Full Duplex Interactivity

Results

Limitations

What's next

The cascade as an event-driven system

Where things get tricky

Continuous processing

Black boxes and reliability don’t go well together

A Better Decomposition

Hybrid event-driven and continuous processing

Decoupling reasoning from interaction

Parallel execution through conversation forking

At Avartha, we’ve been working on making LLM inference real-time. One application we’ve been particularly interested in is conversational voice AI, where the latency of each underlying model has considerable bearing on the design of the system as a whole. The immediate benefit of faster inference is, of course, that the agent can respond faster. Of greater interest to us, however, is the extent to which we can improve its conversational abilities by rethinking the architectural choices made today under tighter inference constraints.

Human conversation is inherently full duplex. We continue to listen as we speak, acknowledge what’s being said to us while our interlocutor is still speaking, and frequently revise what we’re about to say in light of what we’ve just heard. A voice agent has the additional responsibility of accomplishing the task at hand, often involving a fair bit of reasoning and interaction with external systems, all while keeping up with the conversation.

Much of the excitement surrounding recent full-duplex speech-to-speech models stems from the strides they’ve made along both axes. Models like GPT-Live sound more natural: they are adept at turn-taking and backchanneling, and handle interruptions gracefully. Their gains in task completion come largely from delegation to a backend agent, an approach independent of the speech-to-speech architecture.

Yet most voice agents in production today are still traditional cascades, and for good reason. Speech recognition, language modeling and speech synthesis each lend themselves to specialization (domain vocabulary, low-resource languages, custom voices and pronunciations). Each component can also be independently inspected, improved, constrained and substituted. When an agent mishears an account number, for instance, a developer can read the transcript, trace the error to speech recognition, and swap in a model better suited to digits without touching the rest of the system. This gives developers fine-grained control over the behavior of the resulting agent.

This raises the question of whether we can have the conversational dynamics of speech-to-speech systems while retaining the control and observability of a cascade. We believe we can. Full duplex is a capability, not an architecture , and with sufficiently fast inference, much of the gap between the two approaches can be bridged by reconsidering how we decompose the voice agent : where we draw the boxes, what work gets assigned to each component, and the information that flows between them.

In this post, we walk through the design of Ava, a cascaded full-duplex voice agent built with open-weight models, made possible with Avartha’s real-time inference. Ava sits on the Pareto frontier of Sierra’s τ-voice v2 benchmark achieving competitive task completion and superior conversational dynamics.

To build up towards our solution, we must first understand how a traditional cascaded voice agent operates and the core problems it runs into.

A traditional cascade involves three components: speech-to-text (STT), which converts speech to text, a large language model (LLM) in the middle, which reasons over text and decides what to do, and text-to-speech (TTS), which converts text back to speech.

Modularity. Each of these components can, to a large extent, be trained, evaluated, optimized and substituted independently of the others. An improvement in speech recognition can be incorporated into an existing voice agent without having to retrain the rest of it.

Customizability. This is the big one. Beyond prompting, there is a whole host of techniques at our disposal to control the behavior of the individual components: structured decoding to constrain what the LLM can say, configuring the STT with appropriate grounding and keywords, specialized STT models for low-resource languages, pronunciation control and customizing the TTS via the LLM itself, and firewalls that gate speech before it’s played out to the caller.

Observability. Barring the audio going in and out of the system, the information flowing between the models is text. This affords us a great deal of observability into the workings of the voice agent. We know precisely what transcription the LLM was presented with and what text it subsequently produced for synthesis. We can evaluate the LLM in isolation by replaying the former, or intercept and modify the latter before any of it is spoken.

We’ve said very little so far about when each of these components is invoked.

One way of thinking about the traditional cascade is as an event-driven system, much like an epoll loop. The caller has started speaking, a partial transcription is available, the caller has yielded the floor, the agent has finished playing out a sentence, a tool call has returned a result, and so on. Different components of the voice agent subscribe to different events and act upon them.

A lot of machinery goes into the generation of these events. The audio input processing pipeline typically comprises a noise isolation component that isolates the voice of the main speaker (a rather myopic view of the world in that it overfits to the single-caller use case), a Voice Activity Detection (VAD) component which answers the question “is there speech from any speaker?”, and an end-of-turn detection component which determines whether the caller has yielded the floor back to the agent.

There is also the notion of floor negotiation, wherein the participants negotiate the conversational floor by yielding or taking control. This is where barge-in fits in: the caller tries to take the floor away from the agent, and the agent is expected to promptly oblige. There does exist an asymmetry here in that the agent is typically not given the autonomy to take the floor away from the caller! But I digress.

Much of the difficulty in building a traditional cascaded voice agent can be traced back to two things: detecting events of interest and the latency of the components involved.

Event detection. Some events are far easier to detect than others. Knowing that the caller has started speaking takes a few tens of milliseconds of audio and no context at all. Knowing that they have finished their turn can take far more. How hard an event is to detect depends on how quickly we need to detect it and how much context it takes.

Take turn detection. Acoustic silence is a poor indicator of turn completion in isolation. Consider a caller reading out a credit card number in groups of four digits: the pauses between groups are perfectly natural places to take a breath, and incorrect places for the agent to take the floor. Even a syntactically and semantically complete utterance needn’t constitute the end of a turn: “I’d like to change my flight” may well be followed by “to Thursday, if there’s a seat.” An overly eager end-of-turn detector cuts off the caller mid-sentence, while a conservative one introduces additional latency.

These systems run into a similar predicament with barge-ins. Detecting the onset of speech from the caller and promptly suspending audio playback is relatively straightforward. Determining whether the caller intended to take the floor in the first place is considerably harder. An “mhm” from the caller could just as well be a backchannel as an affirmative response to a question the agent has asked.

There is, therefore, a fair bit of semantics involved in what might at first blush appear to be an acoustic problem. To this end, these systems augment acoustic VAD with semantic VAD and turn-taking models that draw on varying amounts of acoustic, linguistic and conversational context to make these determinations. How much of this context we can afford to process, and how frequently, brings us to our second difficulty.

Latency. The pipeline is largely serial, and in our experience chatting with voice agent developers, the LLM is the most expensive piece (P50 TTFT of 1 to 2 s from external providers is not uncommon, when the whole pipeline should ideally run in under 1.2 s). This has implications for both the intelligence of the agent and its conversational dynamics.

For one, there is only so much reasoning we can afford to do on the critical path of a conversation. Every additional token spent reasoning eats into our latency budget, as does every tool call we wait on before resuming the conversation. Traditional cascades end up running LLMs with little to no reasoning, resulting in lower intelligence.

The latency requirements for managing conversational dynamics are arguably even more unforgiving. A caller is willing to wait a second or two for an agent to respond to a query but will be much less accommodating if it takes too long to realize it’s talking over us.

Both problems, event detection and latency, are closely intertwined. Because latency is at such a premium, traditional cascades use smaller models to extract conversational events, despite the fairly sophisticated understanding of the conversational state needed to accurately produce them.

We believe it is this intermingling of problems that is at the core of why traditional cascaded voice agents have underperformed in terms of task completion and conversational dynamics.

The speech community has been working on addressing many of the shortcomings of traditional cascaded voice agents with a new breed of speech-to-speech models. Pioneered by Moshi and popularized by Thinking Machines as interaction models , they are now marketed widely as full-duplex speech-to-speech models ( GPT-Live , Fish Live 3 , Higgs Realtime Duplex , Dessa , to name a few).

One approach, introduced by Moshi , is to consume input and produce output concurrently at a fixed cadence (in Moshi’s case, every 80 ms). In keeping with the epoll analogy, this is a little like polling.

This takes care of most of the event detection problem. The model processes every chunk of incoming audio, irrespective of whether anything of interest has transpired since the last one, and decides what to produce in response (which could very well be silence). Turn-taking, floor negotiation and backchanneling can all be learned implicitly from conversational data, without the need for explicit VAD and turn-detection models.

Then there is the matter of intelligence. Having to produce a frame of audio every 80 ms leaves very little room for reasoning. Systems like GPT-Live address this through delegation. An interaction model (the frontend) holds the conversation, delegating more involved reasoning and tool use to a separate agent (the backend). The backend can take its time reasoning while the frontend continues to interact with the caller.

Much of what makes this approach attractive also makes it difficult to customize. The decisions concerning when to speak, when to yield, when to acknowledge a remark and what to say are now largely internal to the model. A developer has far fewer opportunities to intervene and reliably control these behaviors. Consider a pharmacy agent that mispronounces a medication, or a lender’s agent that must read a disclosure word for word. In a cascade, the first is fixed with an entry in the TTS pronunciation dictionary, and the second by sending the disclosure’s exact text to the TTS. With a speech-to-speech model, both can only be requested in the prompt, and the model may or may not comply. In a demo, that is a quirk. For an agent dispensing medication or lending money, a rule that can only be requested is a liability.

There is also the question of obse

[... truncated for safety ...]

</details>
---
id: inbox_9f172e29
date: 2026-12-08
source_ref: "[[00-inbox/2026-12-08/1320-lobsters-ai-un-cri-de-cur-chiffr-why-restricting-llm-679a]]"
title: "Un cri de cœur chiffré: why restricting LLM usage for cryptography research is bad"
url: https://web.eecs.umich.edu/~paulgrub/essay.html
source: lobsters-ai
published_at: 2026-12-08T21:39:36-06:00
fetched_at: 2026-12-29T14:08:58.868768+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "AI 公司限制用 LLM 做密碼學研究，作者認為這會扼殺公共學術研究。 **Why** 政府與 AI 實驗室因 AI 發現已部署密碼系統的弱點而收緊限制，作者認為這些限制若廣泛套用，會傷害學術與獨立研究。 **What** Anthropic 更新使用政策，禁止用 Claude 開發破解廣泛使用密碼學的新方法，安全措施適用所有客戶，並承認可能「擋下部分非暴力工作」（包括數論與計算複雜度理論研究）。OpenAI 與 Anthropic 於 12/5 聯合承認部分已部署密碼系統有未公開弱點，並限制研究成果的存取。"
key_points:
  - "政策演變：NSA 12/2 呼籲轉向後量子密碼；據 FT 12/4 報導，NSA 要求前沿實驗室暫停密碼研究、工作限於與機構合作的小團隊"
  - "Anthropic 新限制涵蓋「設計新密碼學」與相關數學研究，並承認可能誤判合法工作；原文稱影響約 0.006% 的 Opus 會話"
  - "作者論點：限制會損害產業防禦能力與美國學術密碼學，長期可能使公共密碼學研究萎縮；作者對「開源模型很快追上」的看法持保留"
tags: [cryptography, llm-restrictions, ai-safety, academic-research, nsa-policy]
topics: [security, foundation_models.claude]
importance: 4
novelty: 4
insight_quality: 3
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## Un cri de cœur chiffré: why restricting LLM usage for cryptography research is bad

AI 公司限制用 LLM 做密碼學研究，作者認為這會扼殺公共學術研究。

**Why** 政府與 AI 實驗室因 AI 發現已部署密碼系統的弱點而收緊限制，作者認為這些限制若廣泛套用，會傷害學術與獨立研究。

**What** Anthropic 更新使用政策，禁止用 Claude 開發破解廣泛使用密碼學的新方法，安全措施適用所有客戶，並承認可能「擋下部分非暴力工作」（包括數論與計算複雜度理論研究）。OpenAI 與 Anthropic 於 12/5 聯合承認部分已部署密碼系統有未公開弱點，並限制研究成果的存取。

### 重點
- 政策演變：NSA 12/2 呼籲轉向後量子密碼；據 FT 12/4 報導，NSA 要求前沿實驗室暫停密碼研究、工作限於與機構合作的小團隊
- Anthropic 新限制涵蓋「設計新密碼學」與相關數學研究，並承認可能誤判合法工作；原文稱影響約 0.006% 的 Opus 會話
- 作者論點：限制會損害產業防禦能力與美國學術密碼學，長期可能使公共密碼學研究萎縮；作者對「開源模型很快追上」的看法持保留

**原文：** [lobsters-ai](https://web.eecs.umich.edu/~paulgrub/essay.html)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Un cri de cœur chiffré: why restricting LLM usage for cryptography research is bad

Paul Grubbs

December 8th, 2026

Large language models are proving to be extraordinarily powerful instruments of scientific and mathematical discovery. Cryptography, and in particular cryptanalysis, is no exception. The events of the past several months have made this abundantly clear: AI-assisted cryptanalytic discoveries have already been deemed sufficiently serious to prompt urgent calls from the US government for migration away from widely deployed cryptography.

In the wake of these discoveries, there have been increasingly sweeping proposals to restrict the use of LLMs for cryptographic research. What appears to have begun as internal restrictions at frontier AI laboratories has evolved into a matter of increasing government involvement. The precise scope of these restrictions, and the mechanisms by which they would be enforced, remain unclear. But I am already hearing from colleagues whose attempts to use frontier models for ordinary academic cryptographic research are being rebuffed, in some cases for work that these same models would readily have assisted with only weeks ago. Even as this essay was being written, Anthropic announced sweeping new restrictions on the usage of their LLMs for cryptography.

The thesis of this essay is simple: although the safety concerns motivating these restrictions are legitimate, the restrictions now being contemplated could be nothing short of a catastrophe for public cryptographic research. Over the long term, they could allow the National Security Agency to accomplish in one fell swoop what it has sought at various points over the past half-century: the strangulation of independent, and especially academic, research in cryptography.

The NSA could win the next Crypto War without firing a shot, all in the name of AI safety.

In the remainder of this essay, I'll explain the timeline of recent interactions between governments, the tech industry, AI labs, and academic cryptographers. I'll then explain why these proposed restrictions would be so damaging, suggest some alternate approaches, and end by giving the reader some suggestions on next steps.

1. Timeline and proposals

On December 2, the NSA called for an immediate transition to post-quantum cryptography , citing previously undisclosed discoveries by frontier AI companies affecting deployed cryptographic systems. The same day, the White House, NSA, and CISA issued a joint statement acknowledging the discoveries, and a group of major technology companies endorsed accelerated migration.

Within days, the conversation turned from migration to restriction. The Financial Times reported on December 4 that the NSA had asked frontier labs to pause their cryptographic investigations and confine further work to small teams cooperating with the agency. On December 5, OpenAI and Anthropic jointly acknowledged undisclosed weaknesses in deployed cryptography, and announced restrictions on access to their findings, the withholding of their research methods, and additional safeguards on their models. On December 6, Axios reported that these discussions between government and industry had been under way since the summer, and Reuters reported that the NSA is weighing security clearances for sensitive AI-assisted cryptographic research, limits on commercial users' cryptanalytic capabilities, and privileged NSA access to discoveries. The same day, Sam Altman endorsed government authority over sensitive cryptographic research and its dissemination. On December 7, the New York Times identified elliptic-curve cryptography as an area of concern.

On December 8, Microsoft president Brad Smith proposed that certain dangerous AI capabilities, explicitly including the ability to break encryption, might be reserved for government institutions and national laboratories ( AP ). He also called for mandatory government testing of advanced models and customer verification requirements for cloud providers. The NSA responded that its collaboration with AI laboratories is meant to protect their research and personnel from foreign espionage, and denied that it seeks to slow technological progress. (They then said that they have a very nice bridge they can sell us for a reasonable price.)

In short, what began as a muted buzz of discussion has crescendoed into a deafening roar from frontier labs, major industry players like Brad Smith, and the government. Incredibly, even as this essay was being drafted, Anthropic announced new restrictions on cryptography . The scope of the new restrictions is still unclear, but Anthropic's own announcement concedes that the safeguards, which apply to all customers, "may block some non-violative work, including the design of new cryptography and math research that overlaps with it, like number theory and computational complexity theory."

Anthropic's Usage Policy now prohibits "using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on." The new safeguards cover "research aimed at finding new ways to break widely used cryptography, such as attacks on today's standard algorithms, their post-quantum replacements, or the design of secure communication protocols," and they apply to "all customers, including those in the Cyber Verification Program." According to Anthropic, the changes "aren't intended to restrict adding encryption to an app, developing non-cryptographic quantum algorithms, or finding bugs in cryptography code," and are expected to "affect less than 0.006% of sessions on Opus." Anthropic also acknowledges that the safeguards may "flag permitted work by mistake."

Anthropic's announcement chills me to the bone. Next I'm going to try to make the case that you should feel the same.

2. Impact of restrictions

Broad restrictions on LLM-assisted cryptographic research would be an unmitigated disaster. To understand why, it is worth considering their effects on both industry and academia, over both the short and long term.

Industry

In the near term, poorly designed model safeguards would almost certainly impede efforts to mitigate the very cryptanalytic discoveries that prompted these safeguards in the first place. Understanding the implications of a cryptanalytic result, identifying vulnerable systems, evaluating alternative constructions, and designing secure replacements are all activities for which frontier LLMs could be enormously valuable. To deprive the engineers responsible for securing the Internet of these tools, at precisely the moment when they are most needed, would be an extraordinary own goal.

Over the longer term, American technology companies, and in particular their research laboratories, risk becoming considerably less innovative than their foreign counterparts because they have been denied access to modern scientific instruments. I suspect that companies like Google and Oracle will be able to negotiate exceptions for themselves, obtaining access to versions of frontier models with fewer restrictions. Smaller companies, startups, and independent researchers will be shit out of luck. Among other things, this would constitute a substantial new barrier to entry in the information security industry.

Academia

In the near term, the consequences for academia will appear comparatively trivial. A bunch of cranky assholes, your author chief among them, will bitch and moan about having to go back to working out their proofs with pen and paper and reading LaTeX package documentation. Nobody outside the field will notice or care. Why would they?

In the medium term, some American cryptographers may decamp to European universities, where they hope to enjoy fewer restrictions on their research and free health care. Others will leave academia for frontier AI laboratories, where they will conduct increasingly secretive, effectively classified cryptographic research, punctuated by the occasional global shitstorm when the existence of a particularly interesting result becomes public knowledge.

Some of the best young cryptographers from around the world, many of whom would ordinarily come to the United States for their graduate studies, will instead elect to study elsewhere or stay in their home countries. Xi Jinping will be happy.

It is the long-term consequences for academia, however, that I find genuinely frightening.

As LLMs become increasingly powerful scientific instruments, the expectations placed upon scientists will evolve accordingly. Academic researchers will be expected to produce more results, pursue more ambitious research programs, and accomplish things that would have been prohibitively labor-intensive only a few years earlier. The competition for faculty positions, research funding, and talented graduate students will reflect this new reality.

Cryptographers, starved of the same resources available to their peers in adjacent disciplines, will publish less, raise less money, and recruit fewer students. Computer science departments will become less interested in hiring cryptographers, who will appear considerably less productive than researchers in other areas of computer science. The most ambitious undergraduates will gravitate toward fields in which the possibilities for scientific discovery are expanding, rather than contracting.

As the number of academic cryptographers dwindles, fewer universities will be able to offer courses in cryptography, or even competently teach the subject as part of broader courses in computer security. This, in turn, will diminish the pool of prospective cryptographers and security engineers.

Over the course of a generation, a self-reinforcing process of institutional decline could effectively extinguish public cryptographic scholarship in the United States, which has for decades been the world's preeminent center of cryptographic research.

On the bright side, our great research universities will have a few hundred thousand extra dollars to put toward football coach buyouts.

Xi Jinping and J. Edgar Hoover dance a merry jig together in hell.

Why can't cryptographers simply use models from other providers?

Perhaps we can. There are increasingly capable models produced by Chinese and European laboratories, and there is already some evidence that Chinese frontier laboratories are willing to make their models available to cryptographers.

But aside from the present disparities in research capabilities between these models and the best American models, there is no particular reason to assume that restrictions will remain confined to American model providers. A government sufficiently concerned about the cryptanalytic capabilities of commercially available LLMs might well contemplate restrictions on any provider offering access to American customers, analogous in spirit to the controls on cryptographic software that we saw during the original Crypto Wars.

Whether such restrictions are legally or practically feasible is a separate question. It would be extraordinarily shortsighted to predicate the future of an American scientific discipline on the assumption that the US government will permit its practitioners to circumvent restrictions on domestic scientific instruments by purchasing access to their foreign equivalents.

Won't comparably capable open-weight models be available in six months anyway?

Maybe. I sincerely hope so. The availability of sufficiently powerful open-weight models would considerably ameliorate many of the problems I am describing.

But running these models at the scale required for serious scientific research is expensive, and the model itself is only one component of a sophisticated LLM-assisted research system. The frontier laboratories are investing enormous sums not only in developing better models, but also in developing the reasoning infrastructure, agentic scaffolding, tool integrations, and inference-time techniques that

[... truncated for safety ...]

</details>
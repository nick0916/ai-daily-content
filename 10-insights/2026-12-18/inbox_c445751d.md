---
id: inbox_c445751d
date: 2026-12-18
source_ref: "[[00-inbox/2026-12-18/1320-lobsters-ai-what-was-alphafold-9dc1]]"
title: "What Was AlphaFold?"
url: https://blog.cappnc.org/blog/alphafold-part-two/
source: lobsters-ai
published_at: 2026-12-18T20:15:37-06:00
fetched_at: 2026-12-29T14:07:14.754184+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "AlphaFold 讓更多蛋白質被研究，但未取代實驗，也未明顯改變藥物研發。 **Why** AlphaFold 常被用來論證 AI 將治癒疾病，因此需要實證數據檢驗其實際影響。 **How** 作者解讀 Hill 與 Stein 的論文，該文以統計分析論文量、實驗室時間與專利，並輔以對結構生物學家的問卷。 **What** 研究未解蛋白質的比例增加 23%–32%，實驗室花在結構測定的時間由 47% 降至 40%；2019–2025 年藥物相關專利無統計顯著增加。問卷中僅 6% 的結構生物學家表示總是或多數時候信任 AlphaFold 預測，可省略實驗驗證。"
key_points:
  - "研究未解蛋白質的比例增加 23%–32%；分子置換法中約 12% 研究者改用 AlphaFold 起始結構，先前 98% 以上使用 PDB 結構"
  - "實驗結構論文數量未減，反而增加；實驗室花在結構測定的時間由 47% 降至 40%"
  - "2019–2025 年藥物相關專利無統計顯著增加；問卷中 29% 表示從不信任、42% 表示通常不信任 AlphaFold 預測"
tags: [alphafold, protein-folding, scientific-impact, drug-discovery, hill-stein]
topics: [product_and_org.adoption]
importance: 3
novelty: 3
insight_quality: 4
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## What Was AlphaFold?

AlphaFold 讓更多蛋白質被研究，但未取代實驗，也未明顯改變藥物研發。

**Why** AlphaFold 常被用來論證 AI 將治癒疾病，因此需要實證數據檢驗其實際影響。

**How** 作者解讀 Hill 與 Stein 的論文，該文以統計分析論文量、實驗室時間與專利，並輔以對結構生物學家的問卷。

**What** 研究未解蛋白質的比例增加 23%–32%，實驗室花在結構測定的時間由 47% 降至 40%；2019–2025 年藥物相關專利無統計顯著增加。問卷中僅 6% 的結構生物學家表示總是或多數時候信任 AlphaFold 預測，可省略實驗驗證。

### 重點
- 研究未解蛋白質的比例增加 23%–32%；分子置換法中約 12% 研究者改用 AlphaFold 起始結構，先前 98% 以上使用 PDB 結構
- 實驗結構論文數量未減，反而增加；實驗室花在結構測定的時間由 47% 降至 40%
- 2019–2025 年藥物相關專利無統計顯著增加；問卷中 29% 表示從不信任、42% 表示通常不信任 AlphaFold 預測

**原文：** [lobsters-ai](https://blog.cappnc.org/blog/alphafold-part-two/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

What Was AlphaFold?; or, What We Talk About When We Talk About AI “Curing Cancer” (Pt. 2)

Restructuring

The Protein Folding Problem

AlphaFold Hits the Scene

What AlphaFold Did

What AlphaFold Didn’t Do

“A chain of custody of why”

The Politics of AlphaFold

What AlphaFold Was

Just over a month ago, Google announced that, as part of an overall restructuring effort within their AI research subsidiary DeepMind, they would be splitting up the team responsible for the predictive protein-folding model AlphaFold. Some of the researchers had already left the company; of those who remained, some were moved to other DeepMind teams, while others went to Isomorphic Labs, another company doing similar research.

While this did mean some of the scientists no longer work for Google, Isomorphic Labs is owned by Alphabet, the same holding company that owns Google. It’s run by the Nobel Prize-winning lead researcher behind AlphaFold and former head of AI research at Google, Demis Hassabis. 1

Hassabis is a highly influential figure in the broader AI landscape. Unfortunately, he is, like so many Nobel prize winners , a crank. According to him, “AGI,” or “artificial general intelligence” – a poorly-defined, fundamentally eugenicist concept beloved of Silicon Valley “thought leaders” and gullible journalists, roughly equivalent to “AI that can do anything people do, as well as people do it” – is coming by 2030 (“plus or minus a year”).

(OpenAI, for their part, have recently claimed AGI has already arrived . This imminent transcendence might come as a surprise given that, just a few months ago, OpenAI couldn’t get ChatGPT to stop talking about goblins for no reason .)

In another interview (picked from basically at random), Hassabis reiterates that he is basically certain AI will cure all diseases in our lifetime.

This is a melodramatic claim, one not particularly worth disputing. But in reduced forms, it’s a defense of “AI” you’ve probably heard pretty often: well, I know it’s bad for the environment, but it’s curing diseases or whatever, right?

This is in no small part the result of press surrounding AlphaFold in particular. I don’t think it’s an exaggeration to say that AlphaFold is the most influential public-facing demonstration of the supposedly miraculous capacities of “AI.”

It’s for this reason that I was particularly excited to take a look at the paper “How Artificial Intelligence Shapes 
Science: Evidence from AlphaFold” , by economists of science Ryan Hill and Carolyn Stein. In it, they attempt to analyze how, exactly, AlphaFold has impacted the field it’s supposedly revolutionizing: molecular biology research. In this newsletter, I’m going to take Hill and Stein’s paper as a launching point for thinking about what it is that AlphaFold has — and hasn’t — done.

According to its advocates, AlphaFold has “solved” the protein folding problem. But before we get there, we need to ask the question: what exactly is the protein folding problem?

Proteins are made up of complicated, intricate folded chains of amino acids. Now, on the one hand, researchers studying a given protein can figure out its DNA sequence pretty easily. The process of discovering its three-dimensional structure, however, is much more difficult. Figuring out the structure of a protein typically requires slow, expensive experimental verification.

But what if we could infer this physical structure from the DNA sequence? That would let us move much more quickly, especially through the early stages of the research process.

 A 3D representation of the myoglobin protein ( link )

The attempt to bridge the gap between DNA sequence and physical structure, then, is what researchers call the protein folding problem : as Hill and Stein put it, “can we predict a protein’s three-dimensional structure from its genetic code, without running any experiments?” (1-2)

Solving this problem would have major implications for, among other things, drug and vaccine research. Most drugs work by binding to a targeted protein and changing the way it acts; you can’t design a drug to do that without understanding the shape of the protein. (To take a couple of high-profile examples: both HIV treatments and the SARS-CoV-2 vaccine required knowledge of this three-dimensional structure to design.)

Since 1994, scientists have held a biannual protein-folding prediction contest , gathering to evalute new methods for bridging this gap. The first AlphaFold model was pretty good, but it was AlphaFold2, revealed in 2020, that represented a genuinely shocking improvement over previous techniques for predicting protein structures from DNA sequences.

AlphaFold2 shot past the benchmarks they’d identified as experiment-level accuracy. Both inside and outside of the molecular research community, people reacted intensely to these results. As a representative example, Hill and Stein quote the evolutionary biologist Andrei Lupas: “This will change medicine. It will change research. It will change bioengineering. It will change everything” (3).

Because “everything” is a tricky thing to measure, we’ll narrow our focus a bit. The field most directly impacted by AlphaFold2 has been structural biology , the scientific discipline directly concerned with the shapes of protein structures.

Hill and Stein, therefore, ask the logical next question: how has AlphaFold2 changed the way structural biology research is performed? 2

For one thing, according to Hill and Stein, AlphaFold2 has expanded the range of proteins scientists choose to work on. The most common experimental strategies for figuring out the structure of a protein require taking another protein structure as a “template,” or starting estimate. Before AlphaFold2, scientists usually used a different protein as a template. But the predictions made by AlphaFold2 are usually closer to the final experimental result than a different protein would be.

Thanks to this, scientists have begun researching proteins they wouldn’t have looked into before: “research on unsolved proteins [has] increased by 23% to 32% relative to previously solved proteins” (4).

More granularly, Hill and Stein report that, among researchers using the very common “molecular replacement” technique for the final, reverse-engineering stage of their research, about 12% of researchers now use AlphaFold starting structures (20). This is a huge uptick from the way research was conducted before AlphaFold, when more than 98% of researchers used structures from the Protein Data Bank, an international repository of biomolecular structures founded in 1972.

Likewise, experimental research seems to proceed more quickly than it did before AlphaFold – lab researchers are now spending 40% of their time working on structure determination, down from 47% (23).

That said – if Hassabis and co. are to be believed, AlphaFold and AI-assisted research in general should obviate the need to spend any time in the lab experimentally verifying structures at all. Researchers at the biannual assessment contest regarded a score of 90 on the Global Distance Test-Total Score (GDT_TS) as equivalent to experimental-level accuracy; AlphaFold2 was the first to reach that benchmark
(8). Wouldn't that mean that AlphaFold2 has now outmoded experimental verification?

Apparently not. Researchers are not only failing to replace lab-verified structures with predicted structures – they’re publishing even more experimental results than before (17). (We’ll get more into this later, but it’s worth noting here, too, that only 6% of structural biologists surveyed by Hill and Stein “usually or always trust the results” provided by AlphaFold.)

Even more damningly for the most grandiose claims by Hassabis and co., AlphaFold2 seems to have had a minimal effect on downstream drug R&D.

Between 2019 and 2025, there was no statistically significant increase in either the quantity of relevant medical patents or in the percentage of medical patents which referenced previously-unsolved proteins; since 2025, 5-10% more patents reference them. These results starkly contrast with analogous results in genetic research, where a discovered link between a gene and disease has been found to increase patent applications within 4-5 years by more than 100% (29).

To review: AlphaFold seems to be allowing scientists to research a wider range of proteins. But it hasn’t allowed scientists to forgo experimental research; on the contrary, structural biologists are doing more experimental research than ever before. And this research takes place at the very beginning of the drug research pipeline: drug development hasn’t shifted in any statistically significant way.

But wasn't AlphaFold supposed to change everything?

A recent article by molecular scientist John Trant gives us some insight into why improvements in predictive modeling haven’t translated directly into practical results. The article is really worth reading in its entirety, but I’ll lay out some of the highlights of his critique here:

For one thing, as is so often the case, “AI” output lacks context. Even if it could fill out the entirety of the aforementioned Protein Data Bank, a structure “from the Protein Data Bank is a single frozen conformation of a highly dynamic protein.” Trant continues:

You can’t use that structure directly in a CADD [computer-aided drug design] study without considering dynamics, the protein’s inherent natural environment, the influence of thedligands that the protein was soaked with as a way to reduce motion enough to make a crystal or get a good cryo-electron microscopy ensemble, and more.

But the problem with AlphaFold’s results is even more fundamental than this:

The main problem is that I don’t know how the program got the structure. I can’t track the process back to check the assumptions, the steps, or the models that went into the structure generation. I can’t check if it is right. Getting a good protein model (note, not a structure; almost all useful CADD models are a collection of individual conformations inclusive of a dynamic modeling component) is the most important step in CADD.

Good science requires a “chain of custody of why” connecting input data and observation to an output conclusion. Every step in the logic chain must be auditable by our peers and those who want to use our work. We must be able to challenge and potentially falsify every decision point so that when something inevitably goes wrong, we can try to figure out where we went wrong. Protein-structure models don’t allow for this.

Consequently, I don’t use AlphaFold—or any similar LLM—to generate structures.

And this orientation does not seem unique to Trant. The result of Hill and Stein’s paper I personally found most shocking came from the survey they conducted alongside their statistical research:

Our survey of structural biologists supports this view. As reported in Figure 3, when asked “Do you trust AlphaFold2 or other protein structure predictions enough to skip experimental validation?” 29% [of structural biologists] report that they never trust the predictions and 42% report that they usually do not trust the predictions. Only 6% report that they trust the predictions always or most of the time. This lack of confidence might change over time as the AI tools become more capable, but it is clear that the current majority belief, five years after AlphaFold2, is that experimental insights are still valuable due to imperfect reliability of AI predictions.

Even if AlphaFold could “show its work,” the work scientists need to see is not the elaborate linear algebra which allows AlphaFold to transform a given DNA sequence into a reasonable approximation of what the structure might look like.

To truly solve the protein folding problem, we would need to understand what causes a protein to have the shape it does, what relationship that shape bears to the DNA sequence.

That is, we would need to understand protein folding – we would need 

[... truncated for safety ...]

</details>
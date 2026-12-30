---
id: inbox_87b6b1d9
date: 2026-12-19
source_ref: "[[00-inbox/2026-12-19/1320-lobsters-ai-is-this-a-pigeon-300-c44d]]"
title: "Is this a pigeon? (×300)"
url: https://johnlian.net/posts/wingdex/
source: lobsters-ai
published_at: 2026-12-19T20:30:47-06:00
fetched_at: 2026-12-29T14:07:14.752925+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用 264 萬張照片訓練小型模型，讓鳥種辨識能在瀏覽器與手機離線執行。 **Why** 雲端前沿 LLM 辨識每張約 0.003 美元且需連線，還會忽略地理資訊，不適合上架 App Store。 **How** 以 BioCLIP-2 為參考，經中間大小模型的 Teacher Assistant 蒸餾並用真實鳥種標籤微調；訓練與驗證集以整筆觀察（sighting）切分，避免近似照片灌水分數；再把 iNaturalist 的地理與日期資料壓成約 22 MiB 的離線先驗。 **What** WingCLIP-0.3（39M 參數）在 NABirds 對全部 11,167 種 eBird 物種的 top-1 達 86.8%，BioCLIP-2 為 86.3%，且參數少 7.9 倍；權重以 CC BY-NC 4.0 發布於 Hugging Face。"
key_points:
  - "WingCLIP-0.3 為 39M 參數，NABirds（全部 11,167 種 eBird 物種）top-1 達 86.8%，BioCLIP-2 為 86.3%"
  - "訓練資料取自 iNaturalist 開放資料集 264 萬張，每種上限 500 張、至少 50 張，共 7,555 種；在家中 RTX 3080 訓練，原文指出強裁切會降低準確率、輕度增強較佳"
  - "離線地理先驗：以 iNaturalist 1.57 億筆帶地點與日期的觀察資料壓成約 22 MiB，取代原本 260 MiB 的 BirdLife 範圍圖"
tags: [on-device-inference, knowledge-distillation, clip-model, bird-identification, open-weights]
topics: [foundation_models.open_weights, engineering.inference, engineering.evals]
importance: 3
novelty: 4
insight_quality: 4
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## Is this a pigeon? (×300)

用 264 萬張照片訓練小型模型，讓鳥種辨識能在瀏覽器與手機離線執行。

**Why** 雲端前沿 LLM 辨識每張約 0.003 美元且需連線，還會忽略地理資訊，不適合上架 App Store。

**How** 以 BioCLIP-2 為參考，經中間大小模型的 Teacher Assistant 蒸餾並用真實鳥種標籤微調；訓練與驗證集以整筆觀察（sighting）切分，避免近似照片灌水分數；再把 iNaturalist 的地理與日期資料壓成約 22 MiB 的離線先驗。

**What** WingCLIP-0.3（39M 參數）在 NABirds 對全部 11,167 種 eBird 物種的 top-1 達 86.8%，BioCLIP-2 為 86.3%，且參數少 7.9 倍；權重以 CC BY-NC 4.0 發布於 Hugging Face。

### 重點
- WingCLIP-0.3 為 39M 參數，NABirds（全部 11,167 種 eBird 物種）top-1 達 86.8%，BioCLIP-2 為 86.3%
- 訓練資料取自 iNaturalist 開放資料集 264 萬張，每種上限 500 張、至少 50 張，共 7,555 種；在家中 RTX 3080 訓練，原文指出強裁切會降低準確率、輕度增強較佳
- 離線地理先驗：以 iNaturalist 1.57 億筆帶地點與日期的觀察資料壓成約 22 MiB，取代原本 260 MiB 的 BirdLife 範圍圖

**原文：** [lobsters-ai](https://johnlian.net/posts/wingdex/)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

A Spark

Trademark as a forcing function

Cooking an ML model at home

Reranking by location and season

A reverse geocoder service, but just for birding

Bug bash

Fulfilling my USPTO Statement of Use

Training data and recipe

Two-stage distillation and fine-tuning

Benchmarks

Client-side inference, even in a browser

Inside WingCLIP

Back to the egret

Dogs are sometimes owls

Extinct birds, hybrids, and eBird quirks

WingDex catches my own misidentification

About a year ago, I was taking bird photos at sunrise at Montrose Point Bird Sanctuary in Chicago when a guy with a big lens asked if I’d seen anything cool. I told him:

I just take the pictures and figure it out later, so I have no idea what I’ve seen.

He responded:

Me too. You know it’s called reverse birding , right? Normally people go out with an idea of what birds they want to see and then check them off, but what we do is the opposite, like we do the checklist after getting the pictures. So that makes it reverse .

He said it with so much confidence, I thought it had to be a real thing. When I got home, I looked up whether there were any “reverse birding” apps, only to find out nobody actually uses the term . The closest match was a 2012 blog post calling it “shoot first, ask questions later” birding , and the standard advice was basically “start a checklist 1 while shooting, attach photos later.”

But what if I wanted to use my 300+ pics to update my life list all at once?

Of course, Merlin is great, but it’s phone-only and was not designed for batch processing hundreds of photos. Transferring camera photos to my phone and tapping through them one by one got old fast. For some reason there really wasn’t a streamlined way to dump a batch of photos and update a life list in one pass.

A few months later, a friend told me about GitHub Spark (now retired 🪦), which promised to build a full-stack web app from a prompt:

I figured nothing on the market solved the reverse birding problem well, so maybe I could just prompt a bespoke batch bird-ID app into existence as a fun weekend project. In early 2026, it turned out not to be quite that simple:

Spark was good enough to prove the the basic concept. But, within hours, I started remoting into the underlying Codespace and using regular coding agents to build the app properly. About a week later I migrated the whole app off Spark onto Cloudflare Pages , D1 , and later Workers 2 . Then https://wingdex.app was live.

The app architecture is what you’d expect for a weekend-ish project: not much more than a thin API wrapper.

It did solve the reverse birding problem like how I wanted:

Using a frontier LLM for bird ID feels ridiculous in hindsight. I had no real sense of how accurate it was, and each photo took around 5 seconds. It also ignored geography sometimes and suggested birds like a Western Cattle Egret in Taiwan. I was footing the ~$0.003-per-photo API bill myself so anyone could sign up and use it for free. That was fine while volume stayed tiny and nobody turned my site into a free OpenAI proxy, though it also meant the app couldn’t work offline. Still, it worked well enough to be useful for me.

I had originally called the app “Bird-Dex”, realized there were already a dozen BirdDex variants out there, and felt pretty pleased with myself when I landed on “WingDex” . I briefly asked ChatGPT for a Windex-inspired logo and got about what you’d expect:

I abandoned the cleaning-product aesthetic immediately and ended up drawing a clean green bird icon and custom SF Symbols myself in Inkscape :

Then my wife pointed out there was already a butterfly-identifier app called WingDex on the App Store. Its developer had cranked out dozens of generic *Dex apps, though that one has since disappeared. Since I didn’t want to rename again, I decided the easiest next step was to file a US trademark: the live web app as “in use”, and a not-yet-built iOS app as “intent to use” .

It turns out USPTO filings are public and get scraped within hours. The next morning, a call from Manassas, VA woke me up claiming to be the USPTO and insisting I owed a one-time “declaration fee”. Half asleep, I fell for it, then realized it was a scam and got the money back via a credit card dispute. Learn from me: if you ever file a trademark, use a forwarding service, and actually read the USPTO’s warning about misleading notices .

After that, the project sat untouched for a few months while I got distracted by other things. Then in July, the USPTO approved the trademark for publication. Once the Notice of Allowance arrived, I’d have six months to ship an iOS app or start paying extension fees. That was enough motivation to come back.

A quiet web app calling GPT for a few users was manageable, but putting WingDex on the App Store brought back the worry of waking up to a surprise OpenAI bill. To eliminate that risk and make the app work offline, bird ID had to move onto the client device.

I looked for an existing open-source model I could drop in and found MIT-licensed BioCLIP-2 , trained on 200 million photos of living things and the strongest open bird model available at the time. On a quick sanity check with my own photos, BioCLIP-2 beat GPT on both top-1 (87% vs 83%) and top-5 (96% vs 87%) accuracy, running completely offline for free. Done, right?

Unfortunately - or fortunately, depending on how you look at it - no. BioCLIP-2 is 307 MB, which makes it impractical to ship in a browser or phone, and way past Cloudflare Workers’ 25 MiB per-asset limit for free and unlimited hosting.

So if I wanted BioCLIP-2’s accuracy in a browser on Cloudflare’s free tier, I had to do it myself.

I figured if my smaller model could beat BioCLIP-2’s 86.4% top-1 score on NABirds (Cornell’s ~48,500-photo bird benchmark, scored against all 11,167 global bird species), it would be good enough to ship. To prevent me from scope creeping.

For training data, I downloaded 2.64 million photos from iNaturalist Open Dataset , packed into WebDataset shards. 3 I capped each species at 500 photos so common backyard birds wouldn’t drown out everything else, and required at least 50 photos per species to train on (rarer species still work at runtime through zero-shot text matching), resulting in 7,555 species. I also split training and validation by whole sighting instead of individual photo, since birders upload burst shots of the same bird and near-duplicates across the split would inflate validation scores.

I briefly looked into renting a cloud GPU, did the math on uploading 2.64 million photos at ~14 MB/s while paying by the minute, and decided homelabbing on the RTX 3080 inside my media closet PC ( tomahawk ) was more fun. 4 Before kicking off multi-day jobs, I ran over a dozen smaller 500-species pilot experiments with open_clip to test learning rates, batch sizes, and augmentations (image crops). Surprisingly, aggressive random crops actually hurt accuracy 5 , but light augmentations performed well and became the default for full-scale training.

Distillation alone can’t beat its teacher, since the student only learns to copy the teacher’s outputs. And when the gap between a huge teacher and a tiny student is too wide, distilling straight across can lose accuracy, which is why Teacher Assistant distillation routes through an intermediate-sized model first. I took that idea one step further by fine-tuning the middle model on real bird labels:

Compared to WingCLIP-0.1 ’s smooth 20-epoch curve, WingCLIP-0.3 was nerve-wracking to watch. It wobbled early, stalled around epoch 9, and then picked up again late. It was still climbing at epoch 25 when the learning-rate schedule ended, so a longer 35-epoch run should get even better. But it had already cleared the shipping bar, so no more scope creeping! 🛳️

I benchmarked on NABirds rather than a Kaggle set like Birds 525 because NABirds is curated from real field photography by the Cornell Lab of Ornithology and stays completely separate from my iNaturalist training set. Instead of restricting models to NABirds’s 401 North American species (a huge hint the app never gets in the wild), I scored every open-vocabulary model against the full 11,167-species eBird global taxonomy. 6

Even stopped kind of prematurely, 7 WingCLIP-0.3 reached 86.8% on NABirds, narrowly beating BioCLIP-2’s 86.3% at 7.9× fewer parameters. BioCLIP-2 has to know every plant, insect, fish, and mammal on Earth, while WingCLIP-0.3 only cares about birds, so that wasn’t too crazy. Once adjusted with a spatiotemporal prior (location and month), the 39M model even matches the much larger 632M BioCLIP 2.5.

One caveat on these charts: they only cover open-weight models I could run through the same NABirds harness. Proprietary models like Cornell’s Merlin (trained on private eBird and Macaulay Library data) and iNaturalist’s production CV model aren’t open-weight, so I couldn’t benchmark them; Merlin is still the gold standard for bird ID, but I would really love to see its benchmarks. Also worth noting that EVA-02 iNat21 isn’t a zero-shot CLIP model at all. It uses a fixed 10,000-class supervised head trained on iNaturalist 2021 across all living things, which covers only 384 of the 401 NABirds species (17 renamed ones had to be excluded) and can only pick from its fixed training classes rather than all 11,167 global birds. Its 94.6% is measured over all 10,000 classes (restricting it to just those 384 columns pushes it to 97.1%), so it’s answering a different question than the open-vocabulary models.

The open weights are up on Hugging Face at johnlian/WingCLIP-0.3 under CC BY-NC 4.0 , with full training notes in the model card . Both the weights and WingDex itself are 100% non-commercial, in line with iNaturalist’s dataset terms. As far as I can tell, it may be the strongest open-weight bird-ID model available at this size. 🤔

Getting the model to run fast in a browser, on iOS, and within Cloudflare’s free tier took a few more tricks:

Deleting the frontier LLM bird ID path in August was a huge relief. I ripped out the Turnstile checks, Cloudflare AI Gateway plumbing, and mandatory sign-up gate: anyone could open the site and identify birds immediately with no account, and photos never leave their device.

I had GPT-6.3 Astra make this ✨interactive✨ visualization from a run of WingCLIP-0.3 on one of my egret photos.

From left to right:

For this specific photo, WingCLIP actually got the wrong top-1 (but did get the right top-5) because it confused the Chinese Egret with the Little Egret, which can look very similar in a single photo. The two best clues were still sitting in the photo’s EXIF data: the location and the month, which would have helped rerank the candidates correctly.

Plenty of birds on different continents look nearly identical in a single photo, especially distant, backlit shots or the dreaded little brown birds . Knowing the where and when of a picture makes it way easier to narrow down the possibilities. Even before adding geography, WingCLIP’s ~97% Top-5 accuracy was much higher than its ~87% Top-1: the right bird was almost always on the short list, just occasionally sitting at #2 or #3 behind an overseas lookalike.

Back when GPT was running bird ID, I passed each photo’s GPS coordinates and month straight into the prompt and asked it to treat them as strong priors. 9 That helped, yet GPT still ignored geography sometimes and suggested birds like a Western Cattle Egret in Taiwan. To compensate, I turned BirdLife International’s global range maps into 260 MiB of grid-cell blobs (681,023 cells) in Cloudflare R2 10 and multiplied candidate scores by hand-tuned tiers ( 1.0x present, 0.6x wrong season, 0.35x out of range). Moving on-device meant I couldn’t ship a 260 MiB server-side grid. Fortunately, iNaturalist’s open dataset has 157 million geotagged, dated research-grade observations, and those packed down into one ~22 MiB offline file.

Instead of hand-tuned range multipliers, I swi

[... truncated for safety ...]

</details>
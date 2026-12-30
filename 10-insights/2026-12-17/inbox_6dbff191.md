---
id: inbox_6dbff191
date: 2026-12-17
source_ref: "[[00-inbox/2026-12-17/1319-creator-economy-how-i-got-9m-views-making-beautiful-game-1653]]"
title: "How I Got 9M+ Views Making Beautiful Games and Short Films with AI | Kevin Ngo"
url: https://creatoreconomy.so/p/9m-views-making-ai-games-and-films-kevin-ngo
source: creator-economy
published_at: 2026-12-17T15:00:39+00:00
fetched_at: 2026-12-29T14:05:38.897903+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用多個 AI 工具分工，做出瀏覽器塔防遊戲與 AI 短片。 **How** Claude 負責規劃道路與塔位草圖並寫入程式，ChatGPT Images 依草圖繪製地圖與概念圖，SAM 3 定位道路與塔位，ElevenLabs 生成音效與配樂。 **What** 作品包括 The Last Lantern（90 年代卡通風塔防遊戲）、Still here（48 秒插畫恐龍短片）與 Voidlight（由 73 個 AI 生成模型組成的 3D 動作遊戲）；作者作品累計 9M+ 觀看。"
key_points:
  - "Claude 先在程式中畫出道路與塔位草圖，ChatGPT Images 依草圖繪製地圖，SAM 3 辨識路徑讓怪物與塔放在正確位置"
  - "8 幀角色動畫每幀位置不一致會抖動，作者改用腳本以腳部位置對齊每一幀"
  - "ElevenLabs 生成 46 個音效、9 個循環背景音與 10 首配樂，再由腳本統一音量"
tags: [ai-game-dev, multi-model-workflow, sam-3, image-generation, elevenlabs]
topics: [foundation_models.claude, foundation_models.gpt]
importance: 3
novelty: 3
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## How I Got 9M+ Views Making Beautiful Games and Short Films with AI | Kevin Ngo

用多個 AI 工具分工，做出瀏覽器塔防遊戲與 AI 短片。

**How** Claude 負責規劃道路與塔位草圖並寫入程式，ChatGPT Images 依草圖繪製地圖與概念圖，SAM 3 定位道路與塔位，ElevenLabs 生成音效與配樂。

**What** 作品包括 The Last Lantern（90 年代卡通風塔防遊戲）、Still here（48 秒插畫恐龍短片）與 Voidlight（由 73 個 AI 生成模型組成的 3D 動作遊戲）；作者作品累計 9M+ 觀看。

### 重點
- Claude 先在程式中畫出道路與塔位草圖，ChatGPT Images 依草圖繪製地圖，SAM 3 辨識路徑讓怪物與塔放在正確位置
- 8 幀角色動畫每幀位置不一致會抖動，作者改用腳本以腳部位置對齊每一幀
- ElevenLabs 生成 46 個音效、9 個循環背景音與 10 首配樂，再由腳本統一音量

**原文：** [creator-economy](https://creatoreconomy.so/p/9m-views-making-ai-games-and-films-kevin-ngo)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Upgrade to paid to unlock my personal AI course with 25+ lessons, 18 AI skills, $600+ in AI tool credits, my private Slack community, and monthly live workshops. Get instant access Dear subscribers, Very few people are as creative at making games and videos with AI as Kevin Ngo . His work has received 9M+ views and been featured by Anthropic and other labs. That’s why I’m thrilled to have Kevin write the guest post below walking through exactly how he created two of his best games and a short film: The Last Lantern : A tower defense game that looks like a 90s cartoon. Still here : A short film about the history of the dinosaurs that looks hand-drawn. Voidlight : A 3D Dark Souls-style action game built from 73 AI-generated models. If you want to level up your AI creations, this post is a must-read. The Last Lantern, Still here and Voidlight. I’m proud to partner with Lovable It’s easier than ever to build a mobile app, but getting it published to the App Store is still hard. Lovable now lets you build mobile apps for iOS and Android from a prompt or web app. It also helps you meet Apple’s and Google’s requirements and draft mobile ad campaigns to get users. Use code INFL-PETE-ASBU at checkout for $5 off. Build a Mobile App with Lovable The rest of this post is from Kevin: The Last Lantern: A tower defense game that looks like a 90s cartoon The Last Lantern ( GitHub ) is a tower defense game you can play in your browser. Watch my explainer video, then follow the steps and prompts below to make your own: 1. Kick off the project with a detailed prompt Emberfall in play. The map is one painting, and everything else is drawn on top of it, every frame. To kick off the tower defense game, I worked with Claude to create a prompt with 5 key components: Overview : Create a complete 3D isometric tower defense game: On a dark mountain pass at night, a handful of firelit towers defend the beacon of a ruined keep against endless columns of monsters up a winding road. The look : Use a dark, lovingly lit aesthetic in that hand-drawn 90s style. The camera is a true isometric-style view... The overall vibe is dark, but never so dark that you cannot see. The world and cast : Generate the assets and the land with fal (or another image model). Once you have the character concepts, you could also use Tripo3D for the characters, but rig them properly, and they should look cartoon. How it plays : Hovering a pad or tower highlights it and shows its range ring; clicking or tapping an empty pad opens a small build menu of the four towers with their costs; clicking a tower offers upgrade and sell. Sound : Add synthesized sound with Web Audio: bowstrings and arrow hits, the boom and thump of the cannon, the crack of lightning, sword clashes, monster squeals, coins... The full prompt is 1,400 words. Of course, I didn’t write all of this from scratch — instead I iterated with Claude to cover all 5 components above. 2. Create concept art for reference To land the game’s look, I used ChatGPT Images to paint seven pieces of concept art, including this mock screenshot of the game: One of my seven concept pictures I gave AI this concept art every time I asked for a map, character or tower, so the style stayed consistent. 3. Create the tower defense maps To create the tower defense map, I asked: Claude to plan the road and tower spots in code and draw them as a flat-colored sketch. ChatGPT Images to make a detailed map using the sketch as reference. SAM 3 , a model that finds objects in a picture, to find the painted road and tower spots so the monsters and towers go in the right spots. One level, from Claude’s sketch to the finished game. 4. Animate each character 8 frames at a time To create the monsters, I asked ChatGPT Images to draw a model sheet with every monster in a particular level and their animation frames: The model sheet for Marigold Vale’s five foes, and all eight frames of Strawjack’s walk from one request. Then I asked the same model to draw each monster’s walk as 8 frames on a transparent background: Strawjack’s 8-frame walk cycle. Each frame came back with the monster in a slightly different spot, which made it jitter as it walked. So I asked Claude to write a script to line up every frame by the monster’s feet. Here’s a prompt to generate the scarecrow above, shortened a little: Using the character STRAWJACK, the lanky little scarecrow come to life ... from the reference model sheet, draw a hand-drawn cel animation: 8 frames. View: Strict SIDE view facing right. A looping walk cycle on the spot (treadmill walk, the character stays centred). Motion: A loose floppy shambling walk, arms flopping, wisps of straw trailing, the rake resting on his shoulder. Poses: A full cycle of 8 different poses. Frames 1 to 4 the right foot steps forward (contact, down, passing, up), frames 5 to 8 the left foot steps forward (contact, down, passing, up). Arms swing opposite to the legs. Consistency: Exactly the same character on every frame: same design, proportions, colours, costume and size, and the same scale across all frames. Background: Only this one character: no ground, no cast shadow, no other characters, no text. Transparent background. 5. Describe the sounds and music To make the sounds for the game, I used ElevenLabs to generate 46 effects, 9 background loops and 10 music tracks. I then had Claude create a script to even out the volume so no sound jumps out over the rest. Here’s the prompt and sound for the cannon as an example: old bronze cannon firing, deep punchy boom with a short smoky tail, cartoon film sound effect And here’s the prompt and music for the Emberfall theme: Adventurous orchestral underscore in the style of a 1990s hand-drawn animated fantasy film: night on a mountain pass, steady marching pizzicato strings and snare, mischievous bassoon and clarinet for sneaking goblins, noble french horn theme for the defenders, medium tempo, loopable, instrumental 6. Playtest with real players and iterate When you’re building a game, you want to get it into the hands of real players as soon as possible to get feedback and see if it’s fun. For example, many players said that the map below looked too yellow, so I asked Claude to adjust the color tint: Marigold Vale before and after the color fix. And that’s it! If you follow these 6 steps, you can make your own game too. Still here: A 48-second illustrated film about the history of the dinosaurs Still here tells the history of the dinosaurs on one sheet of paper, from an egg to the birds that are still here. Every frame is drawn in JavaScript with Claude: This is the easiest one to try yourself because it’s close to a single prompt. Here’s the prompt that I gave to Claude, lightly cleaned up: 
 
 
 Read more

</details>
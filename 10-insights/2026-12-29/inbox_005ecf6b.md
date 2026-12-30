---
id: inbox_005ecf6b
date: 2026-12-29
source_ref: "[[00-inbox/2026-12-29/1320-github-trending-agent-tools-0x0funky-agent-sprite-forge-12-179-2-028-c176]]"
title: "0x0funky/agent-sprite-forge ⭐ 12,179(今日 +2,028)"
url: https://github.com/0x0funky/agent-sprite-forge
source: github-trending-agent-tools
published_at: 2026-12-29T13:20:44.615931+00:00
fetched_at: 2026-12-29T14:08:58.873898+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "用 agent skills 把一句需求變成 2D 遊戲美術，甚至做出可在瀏覽器玩的小遊戲。 **Why** 作者指出 Claude Code 很會指揮但不會畫圖，需要搭配一個能出圖的 AI。 **How** 透過 Claude Code plugin 或 Codex 安裝 skill，呼叫已登入的 Codex、Grok 或 Antigravity CLI 出圖，不需 API key，工具另外負責量測與修正（背景、像素格、尺寸、色彩、時序）。 **What** 輸出 PNG 幀與 sheet、Aseprite、Godot 4、WebM/MP4、Tiled/LDtk 地圖與單一 HTML 可玩頁面；可選 ffmpeg 5.1 以上與 Blender 4.2 以上。GitHub 星數 12,179，今日 +2,028。"
key_points:
  - "分工：Claude Code 負責指揮，Codex、Grok 或 Antigravity 其一負責繪圖；作者稱四種組合都以同一張 sprite 與同一需求測試"
  - "功能：角色、動作、地圖、圖示與道具，以及可在瀏覽器遊玩的頁面；MIT 授權"
  - "限制：作者自述手與臉需人工檢查；可玩頁面只在 Windows 上以 Chrome 與 Edge 測試；生成素材受各 AI 供應商條款約束"
tags: [game-art, sprite-generation, agent-skills, claude-code, pixel-art]
topics: [agents.coding_agents]
importance: 3
novelty: 3
insight_quality: 3
insight_type: tool
deep_dive_candidate: false
deep_dive_approved: false
---

## 0x0funky/agent-sprite-forge ⭐ 12,179(今日 +2,028)

用 agent skills 把一句需求變成 2D 遊戲美術，甚至做出可在瀏覽器玩的小遊戲。

**Why** 作者指出 Claude Code 很會指揮但不會畫圖，需要搭配一個能出圖的 AI。

**How** 透過 Claude Code plugin 或 Codex 安裝 skill，呼叫已登入的 Codex、Grok 或 Antigravity CLI 出圖，不需 API key，工具另外負責量測與修正（背景、像素格、尺寸、色彩、時序）。

**What** 輸出 PNG 幀與 sheet、Aseprite、Godot 4、WebM/MP4、Tiled/LDtk 地圖與單一 HTML 可玩頁面；可選 ffmpeg 5.1 以上與 Blender 4.2 以上。GitHub 星數 12,179，今日 +2,028。

### 重點
- 分工：Claude Code 負責指揮，Codex、Grok 或 Antigravity 其一負責繪圖；作者稱四種組合都以同一張 sprite 與同一需求測試
- 功能：角色、動作、地圖、圖示與道具，以及可在瀏覽器遊玩的頁面；MIT 授權
- 限制：作者自述手與臉需人工檢查；可玩頁面只在 Windows 上以 Chrome 與 Edge 測試；生成素材受各 AI 供應商條款約束

**原文：** [github-trending-agent-tools](https://github.com/0x0funky/agent-sprite-forge)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.

Agent Sprite Forge

One AI subscription is enough

Quickstart

What it makes

What to say

How it works

Games made with it

All pages

License and credits

Star history

Languages: English | 繁體中文 | 简体中文 | 日本語 | 한국어

 

 

 Agent skills that turn a request into 2D game art: characters, moves, maps, and whole games you can play in the browser. For Claude Code, Codex, Grok and Antigravity. One AI subscription is enough , and you need no API key.

 Which AI? · Quickstart · What it makes · Prompts · Games · All pages · Changelog 

 ▶ Films: what is new in v1.1 (75 s) · what each AI can do (66 s) · the three games above (1:43) 

 Want it without the setup? We're thinking about a browser version: describe a character, get it back with all its moves. Would you use it? 3 questions → Using ASF in your product? We can adapt and maintain it for you. Talk to us on X or write to hello@suixu.ai .

Codex, Grok or Antigravity can each do it alone. Claude Code directs very well but cannot paint, so it needs one of them beside it.

Here four set-ups got the same finished sprite and the same request, a flying side kick. All they had to go by was ASF's guides:

 

One sentence is enough as well. Each of these two otters, sprite and blow, was made by one AI alone from "A stout otter lumberjack in a checked shirt with a big axe, true pixel art for a side-view action game: standing and breathing, and one heavy blow with the axe."

 Codex: 5 pictures, 13 minutes. Grok: 6 pictures and a clip, 30 minutes. 

One run each, so this shows what each set-up can do and is no ranking. The stage, the posts and logs, the light, the blow effects and the slow motion were added by us.

To get our pick , sign in to the Codex and Grok CLIs on the same computer and say this in Claude Code:

What each AI can and cannot do, how our pick works, and every run with its weak spots →

1. Install. In Claude Code, as a plugin:

In Codex, Grok or Antigravity:

2. Open a new session and say what you want. The agent paints with the Codex, Antigravity or Grok CLI you are signed in to; API keys are optional.

3. Only for some things: clips need ffmpeg 5.1 or newer; HD-2D battles and side-scrollers need Blender 4.2 or newer (free). All requirements

Also: maps with collision for Tiled, Godot 4 and LDtk, and icons, props and effects.

Fill in the brackets with your own world; the agent asks for what is missing.

More prompts →

Three things to know. Look at hands and faces yourself: the tools cannot judge them. Playable pages are web pages, not engine projects, and were tried in Chrome and Edge on one Windows PC. And what is proven, and what is not, stands in the known limitations .

The three at the top are ours: an HD-2D boss battle, a side-scroller on a rainy harbour street, and a living map with a small story ( how they were made ). Yours will not look like them, because ASF has no look of its own .

 Earlier games and pieces → 

License: MIT, see LICENSE . It covers this repository's code and documentation, not what you generate with it: pictures and videos from an AI model are subject to that provider's terms. Do not trace or prompt for characters or people you do not own.

Third parties: the optional pixel effects route runs pixelfx by Patch, a separate MIT project that you clone yourself; it is not bundled here. Every render writes a CREDITS.txt : keep it with the frames and credit pixelfx in your game. pixelfx in turn credits Sprite Fusion's pixel-art VFX by Hugo Duprez (MIT) and Hollow Crown by rehan-remade (MIT). The effects in our hibit pictures are credited in CREDITS-pixelfx.txt . All details: THIRD_PARTY_NOTICES.md .

You say what you want. The agent asks for what is missing and plans size, view and motion.

An AI draws it , the one you already have. You approve the first picture before anything is built on it.

Tools measure and mend : background, pixel grid, size, colours, timing, feet that must not slide. Only the bad drawing is painted again.

You get files for your engine : PNG frames and sheets with timing, Aseprite, Godot 4, WebM and MP4 for the web, Tiled and LDtk for maps, one HTML file for a playable page.

Use $video2dsprite and $generate2dsprite on my finished sprite hero.png: [the move, from the
wind-up to the way back to standing]. Take the movement from a Grok clip, then have Codex paint
every drawing clean on the sprite's own dots. Show me the frames you chose before you paint.

claude plugin marketplace add 0x0funky/agent-sprite-forge --sparse .claude-plugin skills
claude plugin install agent-sprite-forge@agent-sprite-forge
python -m pip install " numpy>=1.26 " " Pillow>=10.1 " " scipy>=1.11 "

git clone https://github.com/0x0funky/agent-sprite-forge.git cd agent-sprite-forge
python -m pip install -r requirements.txt
python tools/install_skills.py --apply --host codex # Grok: --host grok Antigravity: --host agents

Use $generate2dsprite to make a master still of [who] for a 2D [kind of game], side view, facing
right. Show me three takes. Then use $video2dsprite to turn the one I approve into idle, run,
attack and hurt, and export it for Godot.

Use $generate2dsprite on my finished sprite hero.png and let the image model design an attack
from key drawings, no video clip: [what happens, from the wind-up to the way back to standing,
and what each hand does]. Show me the six key drawings before you go on.

Use $generate2dsprite to make [two or three things] that turn, take light and break, in the
manner of style.png, as my game sees them from above at a slant.

Use $generate2dmap to make a living map from above that I can walk through in the browser: [a
place], [when], made of [two or three materials]. Only there one finds [three things].

Use $generate2dmap to make an HD-2D boss battle I can play in the browser: [who] against [what],
in [where and when]. [Which parts of it] can break off, and then it fights in another way. First
show me four manners to choose from.

</details>
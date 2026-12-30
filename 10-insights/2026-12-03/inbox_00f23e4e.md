---
id: inbox_00f23e4e
date: 2026-12-03
source_ref: "[[00-inbox/2026-12-03/1319-tomsguide-chatgpt-how-to-reverse-engineer-almost-any-app-w-485d]]"
title: "How to reverse-engineer almost any app with AI — and why you’d want to try it"
url: https://www.tomsguide.com/ai/how-to-reverse-engineer-almost-any-app-with-ai-and-why-youd-want-to-try-it
source: tomsguide-chatgpt
published_at: 2026-12-03T06:30:00+00:00
fetched_at: 2026-12-29T14:02:20.585760+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "先定義輸入、輸出與規則，再請 AI 做出你每天手動重複的小工具，以餐廳分帳為例。 **Why** 現成 app 常只做到一半，例如算出金額後還要手動抄到試算表，使用者得自己補完最後一步。 **How** 先用可心算的範例寫下規則，再把規則寫進 prompt，請 Claude 以 Artifact 建置互動式小工具，並用預先算好的案例逐一驗證。 **What** 作者示範的餐廳分帳工具，共享菜品平均分攤，稅與小費依各人點餐比例分配，總額需精確到分；例如 $10 前菜三人平分時會差一分錢，需請 Claude 處理餘數後重跑測試。"
key_points:
  - "先寫一組可心算的驗證案例：兩人點 $20 與 $10 主餐、共享 $10 前菜，加 $4 稅與 $4 小費，應付分別為 $30 與 $18。"
  - "在 prompt 中明確寫出分攤規則，例如共享項目平均分給選取的人、稅與小費依各人餐點比例分配，並要求總額相符到分。"
  - "測試時用細節（如一分錢餘數）檢查，發現問題就用白話回饋給 AI 修正；作者建議從每次手動重複的步驟（如合併食譜食材成購物清單）開始。"
tags: [reverse-engineering, claude-artifacts, vibe-coding, prompt-design, test-cases]
topics: [agents.coding_agents, product_and_org.adoption]
importance: 2
novelty: 2
insight_quality: 4
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## How to reverse-engineer almost any app with AI — and why you’d want to try it

先定義輸入、輸出與規則，再請 AI 做出你每天手動重複的小工具，以餐廳分帳為例。

**Why** 現成 app 常只做到一半，例如算出金額後還要手動抄到試算表，使用者得自己補完最後一步。

**How** 先用可心算的範例寫下規則，再把規則寫進 prompt，請 Claude 以 Artifact 建置互動式小工具，並用預先算好的案例逐一驗證。

**What** 作者示範的餐廳分帳工具，共享菜品平均分攤，稅與小費依各人點餐比例分配，總額需精確到分；例如 $10 前菜三人平分時會差一分錢，需請 Claude 處理餘數後重跑測試。

### 重點
- 先寫一組可心算的驗證案例：兩人點 $20 與 $10 主餐、共享 $10 前菜，加 $4 稅與 $4 小費，應付分別為 $30 與 $18。
- 在 prompt 中明確寫出分攤規則，例如共享項目平均分給選取的人、稅與小費依各人餐點比例分配，並要求總額相符到分。
- 測試時用細節（如一分錢餘數）檢查，發現問題就用白話回饋給 AI 修正；作者建議從每次手動重複的步驟（如合併食譜食材成購物清單）開始。

**原文：** [tomsguide-chatgpt](https://www.tomsguide.com/ai/how-to-reverse-engineer-almost-any-app-with-ai-and-why-youd-want-to-try-it)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Splitting a dinner bill is easy until two people share an appetizer, one person orders a second drink and someone says, “Let’s just divide it by four.” If you ordered a sandwich and a soda, that’s how you end up paying $38 for lunch. We've all been there. A bill-splitting app already gives you the basic idea. You enter what everyone owes and it does the math. But for a restaurant check, it would be easier to start with what everyone ordered. Tap the names of the people who shared the fries, enter the tax and tip once and let the app work out what each person owes. That’s a small example of what it means to reverse-engineer an app with AI. You figure out what goes in, what comes out and what rules connect the two. Then you give an AI coding tool like Claude Codex or ChatGPT Work those rules and ask it to build a version that works the way you want. Work backward from the result you want (Image credit: Anthropic ) In the situation above, just picture the screen you’d want to see when the check comes. You need a total next to each person’s name, and those totals should add up to what the restaurant charged. Work backward from there. Each menu item goes to the person who ordered it, shared dishes are divided among the people who ate them, and tax and tip are split based on each person’s share of the food and drinks. It helps to write out one example before you touch a prompt. If three people split a $12 appetizer, each should owe $4 for it. When you add a fourth person to the table, their share should change only if you assign them to that dish. Tiny rules like that are easy to skip. They’re also what make the tool work the way you expect. Give Claude a real example to build around (Image credit: Future) Claude can preview small interactive tools as Artifacts , so you can try this in a chat and see how the calculator behaves as you use it. An example prompt could be: Build a restaurant bill splitter as an interactive Artifact. Let me add people by name, enter each menu item and its price, and select who ordered or shared it. Split shared items evenly among the people I select. Give me fields for the dollar amounts of tax and tip, then divide those amounts in proportion to what each person ordered. Show each person’s itemized share and final total. Make sure all the totals add up to the full check down to the cent. Once the app has been created, give it a try. Start with a check you can verify in your head. Two people order $20 and $10 entrées and share a $10 appetizer. Add $4 in tax and $4 in tip. The person who ordered the $20 entrée should owe $30. The other should owe $18. Then try a $10 dish split three ways. If the app charges everyone $3.33, it’s a penny short. Ask Claude to handle the leftover cent and run both checks again. It’s easier to catch that at home than with four people waiting to see what they owe. Play around with the app before you use it in the real world. If you spot any issues, run it by Claude and explain the problems. It can work them out just by using simply language; no coding needed. Start with the thing you keep doing by hand You can try reverse engineering just about anything. Maybe you already know which app you’d pick. It’s the one you open to get a number and then copy that number into a spreadsheet because the app stops one step short. A recipe scaler might get you from four servings to seven, but you still have to combine the ingredients from two recipes into one grocery list. That extra step is a good first project. You already know how it should work because you’ve been doing it yourself. You can reverse engineer just about anything with Claude Code or Gemini or Codex. Give it a try and let me know what you make in the comments. More from Tom's Guide 7 things you can do with Claude Code that have nothing to do with coding Claude just got 3 powerful new tools — and they could replace some of your favorite apps Stop using Claude to write emails — try these 7 everyday prompts instead

</details>
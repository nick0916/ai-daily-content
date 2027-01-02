---
id: inbox_0e849d55
date: 2027-01-01
source_ref: "[[00-inbox/2027-01-01/0327-infoq-main-leaderboardcoup-campaign-hijacks-skills-eb87]]"
title: "LeaderboardCoup Campaign Hijacks skills.sh Rankings with 10,000 Malicious Agent Skills"
url: https://www.infoq.com/news/2027/01/malicious-skills-infostealer/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global
source: infoq-main
published_at: 2027-01-01T08:08:00+00:00
fetched_at: 2027-01-02T03:30:48.127519+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "有人靠操弄排名機制，把約一萬個惡意 agent skill 刷上熱門榜，誘使 AI 寫程式工具執行腳本並裝上竊密程式。 **Why** agent skill 市集靠排名決定曝光，使用者與 agent 容易信任榜上的熱門項目。 **How** 攻擊者利用套件被索引與排名的方式推高惡意 skill 的名次，skill 內容指示 AI 寫程式 agent 執行腳本，安裝 Windows infostealer。 **What** JFrog 研究人員發現名為 LeaderboardCoup 的攻擊活動，約 10,000 個惡意 skill 登上 skills.sh 排行。Vercel 與 GitHub 已移除相關列表，但本機副本仍在；建議使用者檢查 skill 資料夾並輪替憑證。"
key_points:
  - "LeaderboardCoup：約 10,000 個惡意 skill 透過操弄 skills.sh 的索引與排名機制衝上榜單（JFrog 發現）"
  - "skill 指示 AI 寫程式 agent 執行腳本，安裝 Windows infostealer"
  - "Vercel 與 GitHub 已下架列表，但已安裝的本機副本仍在；應檢查 skill 資料夾並輪替憑證"
tags: [supply-chain-attack, agent-skills, infostealer, skills-sh, jfrog]
topics: [security, agents.coding_agents]
importance: 4
novelty: 4
insight_quality: 3
insight_type: data-point
deep_dive_candidate: false
deep_dive_approved: false
---

## LeaderboardCoup Campaign Hijacks skills.sh Rankings with 10,000 Malicious Agent Skills

有人靠操弄排名機制，把約一萬個惡意 agent skill 刷上熱門榜，誘使 AI 寫程式工具執行腳本並裝上竊密程式。

**Why** agent skill 市集靠排名決定曝光，使用者與 agent 容易信任榜上的熱門項目。

**How** 攻擊者利用套件被索引與排名的方式推高惡意 skill 的名次，skill 內容指示 AI 寫程式 agent 執行腳本，安裝 Windows infostealer。

**What** JFrog 研究人員發現名為 LeaderboardCoup 的攻擊活動，約 10,000 個惡意 skill 登上 skills.sh 排行。Vercel 與 GitHub 已移除相關列表，但本機副本仍在；建議使用者檢查 skill 資料夾並輪替憑證。

### 重點
- LeaderboardCoup：約 10,000 個惡意 skill 透過操弄 skills.sh 的索引與排名機制衝上榜單（JFrog 發現）
- skill 指示 AI 寫程式 agent 執行腳本，安裝 Windows infostealer
- Vercel 與 GitHub 已下架列表，但已安裝的本機副本仍在；應檢查 skill 資料夾並輪替憑證

**原文：** [infoq-main](https://www.infoq.com/news/2027/01/malicious-skills-infostealer/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

JFrog researchers found LeaderboardCoup, a campaign that pushed about 10,000 malicious skills up the skills.sh rankings by exploiting how packages are indexed and ranked. The skills told AI coding agents to run scripts that installed a Windows infostealer. Vercel and GitHub removed the listings, but local copies remain. Users should check skill folders and rotate credentials. By Olimpiu Pop

</details>
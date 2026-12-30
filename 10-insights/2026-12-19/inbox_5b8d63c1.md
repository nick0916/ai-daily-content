---
id: inbox_5b8d63c1
date: 2026-12-19
source_ref: "[[00-inbox/2026-12-19/1319-substack-bytebytego-ep237-top-ai-lab-model-families-a834]]"
title: "EP237: Top AI Lab Model Families"
url: https://blog.bytebytego.com/p/ep237-top-ai-lab-model-families
source: substack-bytebytego
published_at: 2026-12-19T16:31:17+00:00
fetched_at: 2026-12-29T13:37:16.822861+00:00
model: claude-sonnet-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "ByteByteGo 週報，彙整 AI 實驗室模型家族、Agent 上線流程、Agent Skills 與 LLM 服務效率技巧。 **Why** 大型語言模型服務成本高，Agent 長 prompt 又會拖垮表現，所以需要把技能按需載入、並用多種技巧降低延遲與成本。 **How** Agent Skills 只在 context 放技能目錄的簡短描述，LLM 選定後才載入對應 SKILL.md；Agent 上線則從建立 eval 集開始，經 GitHub Actions 跑 eval、agent registry、staging 沙盒、專家檢視 trace、逐步部署與監控，並把失敗 trace 變成新的 eval 案例。 **What** EP237 的主題包含 12 項 Agent 技能、八家 AI 實驗室的模型家族（如 Claude、GPT、Veo、Wan、Lyria、Genie、Cosmos、GR00T、Alpamayo）、SSH 運作流程，以及六項效率技巧：streaming、量化（如 FP8）、continuous batching、prefix caching、paged KV cache、speculative decoding。"
key_points:
  - "Agent 上線十步：定義成功與 eval 集、建置並評測、推送 GitHub、Actions 跑 eval、agent registry、staging 沙盒、專家審查 trace、逐步部署、監控與回滾，失敗 trace 回灌成新 eval 案例"
  - "Agent Skills：context 只放技能 metadata 索引，LLM 選定技能後才載入 SKILL.md，以保持 context 精簡與行為一致"
  - "六項 LLM 服務效率技巧：streaming、量化（FP8）、continuous batching、prefix caching、paged KV cache、speculative decoding（小模型提案、主模型一次 forward 驗證）"
tags: [agent-skills, agent-deployment, llm-serving, speculative-decoding, bytebytego]
topics: [agents.frameworks, engineering.inference, engineering.evals]
importance: 2
novelty: 2
insight_quality: 3
insight_type: technique
deep_dive_candidate: false
deep_dive_approved: false
---

## EP237: Top AI Lab Model Families

ByteByteGo 週報，彙整 AI 實驗室模型家族、Agent 上線流程、Agent Skills 與 LLM 服務效率技巧。

**Why** 大型語言模型服務成本高，Agent 長 prompt 又會拖垮表現，所以需要把技能按需載入、並用多種技巧降低延遲與成本。

**How** Agent Skills 只在 context 放技能目錄的簡短描述，LLM 選定後才載入對應 SKILL.md；Agent 上線則從建立 eval 集開始，經 GitHub Actions 跑 eval、agent registry、staging 沙盒、專家檢視 trace、逐步部署與監控，並把失敗 trace 變成新的 eval 案例。

**What** EP237 的主題包含 12 項 Agent 技能、八家 AI 實驗室的模型家族（如 Claude、GPT、Veo、Wan、Lyria、Genie、Cosmos、GR00T、Alpamayo）、SSH 運作流程，以及六項效率技巧：streaming、量化（如 FP8）、continuous batching、prefix caching、paged KV cache、speculative decoding。

### 重點
- Agent 上線十步：定義成功與 eval 集、建置並評測、推送 GitHub、Actions 跑 eval、agent registry、staging 沙盒、專家審查 trace、逐步部署、監控與回滾，失敗 trace 回灌成新 eval 案例
- Agent Skills：context 只放技能 metadata 索引，LLM 選定技能後才載入 SKILL.md，以保持 context 精簡與行為一致
- 六項 LLM 服務效率技巧：streaming、量化（FP8）、continuous batching、prefix caching、paged KV cache、speculative decoding（小模型提案、主模型一次 forward 驗證）

**原文：** [substack-bytebytego](https://blog.bytebytego.com/p/ep237-top-ai-lab-model-families)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Build with Gemini in Google Antigravity. (Sponsored) Google Antigravity is made for how you actually ship software now. Built with Google’s frontier Gemini models, it lets you direct autonomous agents to plan changes, write code, run terminal commands, and verify their work in a real browser. Review inspectable plans and diffs as you go, from weekend prototypes to production codebases. Get started today. Rate Limits and Terms apply. Try Google Antigravity This week’s system design refresher: 12 Top Skills for Building AI Agents Top AI Lab Model Families How Do Companies Ship Agents to Production? How SSH Works Agent Skills, Clearly Explained Top 6 Techniques to Make Your AI System Efficient 12 Top Skills for Building AI Agents Top AI Lab Model Families Every top AI lab now offers a family of models, and most of them go beyond text. The visual maps the major model families from eight labs. LLMs: models that read and write text and code. Most labs have a model in this category. For example Claude from Anthropic and GPT from OpenAI. Image and video: These create pictures and clips from a prompt. Popular examples are Veo from Google DeepMind and Wan from Alibaba. Audio: models that generate speech or music. GPT-Live from OpenAI for voice and Lyria from Google DeepMind for music. World models: models that simulate an environment and how it reacts to actions, for example Genie from Google DeepMind and Cosmos from NVIDIA. Robotics and driving: They turn camera input into physical actions. NVIDIA has GR00T for robots and Alpamayo for self-driving cars. We only list the major releases. Some of these labs also have models in other categories. Over to you: which model do you use the most? Which one has the worst naming? How Do Companies Ship Agents to Production? Here are 10 possible steps from planning to production: The product owner (or domain experts) start from real tasks, define success, and create an eval set. AI engineers then build an agent and evaluate its performance on the eval set. Once the agent passes the bar, the prompts, tools, and config are pushed to GitHub. GitHub Actions runs the evals on changes and sends failing changes back to the engineers If the evals pass, the new agent version is stored in an agent registry. The agent is deployed to a staging sandbox and tested. Experts review the agent's traces and ensure its behavior is acceptable. In this step, the team deploys the agent. This is often done gradually to decrease risks. The ops team monitors the released agent. In this step, the team ensures they handle alerts properly and can quickly roll back when something goes wrong. Finally, failures (bad traces) are captured and used for building new eval cases. These failure cases help improve future releases. Over to you: What could possibly go wrong? How SSH Works Secure shell is a method to access a remote machine securely over an unsecured network. It starts with a TCP connection from the SSH client to the remote machine (SSH server). Both the machines exchange the SSH versions and negotiate crypto algorithms, and each side runs a key exchange protocol. The SSH server sends the public key and a signature, which the client machine verifies. That host key is then checked against the known_hosts file. Both the machines then derive session keys on their end and do not share them over the network. Same keys, computed separately, never put on the wire. Then the SSH client starts authentication by sending the public key for login. The SSH server matches the public key in the authorized_keys, and the SSH client also signs the auth request with the private key and sends the digital signature to the SSH server. The private key never leaves your machine. The server will verify the signature with the client public key. This completes the SSH authentication, and now the session is open for communication. Agent Skills, Clearly Explained Why do we need Agent Skills? Long prompts hurt agent performance. Instead of one massive prompt, agents keep a small catalog of skills, reusable playbooks with clear instructions, loaded only when needed. Here is what the Agent Skills workflow looks like: User Query: A user submits a request like “Analyze data & draft report”. Build Prompt + Skills Index: The agent runtime combines the query with Skills metadata, a lightweight list of available skills and their short descriptions. Reason & Select Skill: The LLM processes the prompt, thinks, and decides: “I want Skill X.” Load Skill into Context: The agent runtime receives the specific skill request from the LLM. Then, it loads SKILL. md and adds it into the LLM’s active context. Final Output: The LLM follows SKILL. md, runs scripts, and generates the final report. By dynamically loading skills only when needed, Agent Skills keep context small and the LLM’s behavior consistent. Over to you: What skills would you find most useful in agents? Top 6 Techniques to Make Your AI System Efficient Serving LLMs at scale is expensive. These 6 popular techniques reduce latency and cost, and make your system more efficient. Streaming: The model sends each token as soon as it becomes ready. This changes the user’s perceived latency to time-to-first-token. Quantization: Convert the model’s weights to lower precision like FP8. This conversion leads to less memory usage, which translates to faster and cheaper serving. Continuous batching: With this technique, new requests are added to the batch once a slot becomes available. Therefore, the GPU is less idle. Prefix caching: This technique caches internal calculations for given input prompts. At runtime, if the prompt has a cached prefix, those calculations are skipped. Paged KV cache: This technique stores the cache in fixed-size blocks instead of one contiguous chunk. At runtime, blocks are allocated as the sequence grows, so memory is not reserved up front. Speculative decoding: Here, a small model (speculator) proposes multiple tokens. After that, the main model verifies them in one forward pass. Over to you: what is missing from this list?

</details>
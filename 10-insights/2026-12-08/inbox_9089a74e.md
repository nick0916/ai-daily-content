---
id: inbox_9089a74e
date: 2026-12-08
source_ref: "[[00-inbox/2026-12-08/1319-tomsguide-chatgpt-forget-uploading-your-medical-records-to-5daa]]"
title: "Forget uploading your medical records to ChatGPT — Google's new AI can run entirely offline"
url: https://www.tomsguide.com/ai/forget-uploading-your-medical-records-to-chatgpt-googles-new-ai-can-run-entirely-offline
source: tomsguide-chatgpt
published_at: 2026-12-08T06:15:00+00:00
fetched_at: 2026-12-29T14:01:36.884945+00:00
model: claude-haiku-5-5
tokens_in: 0
tokens_out: 0
summary_zh: "病歷不上傳雲端，用本地模型在 Mac 上整理血檢與報告。 **Why** 原文指出，許多人不願把病歷上傳到 ChatGPT 或 Claude，本地執行是一種折衷方案。 **How** 開發者 Ashutosh Shrivastava 的 KinDesk 以 Ollama 執行 MedGemma 2 的 26B 模型，後端為 FastAPI 與 SQLite，前端為 React 19，並包成小於 2MB 的原生 Swift App；每位家人使用獨立資料庫，病患隔離由後端強制執行。 **What** MedGemma 2 有 4B（行動與邊緣裝置）與 26B 混合專家兩版，已驗證 128K context。Google 估計 26B 全精度約需 58GB 推論記憶體，小模型混合精度版約 4–5GB，可望在相容的手機與平板離線運作。原文提醒 MedGemma 2 須經獨立驗證，不可直接用於診斷或治療建議。"
key_points:
  - "KinDesk 在 Mac 本地以 Ollama 執行 26B 模型，可解析血液檢查、掃描與臨床文件，追蹤指標變化並產生就診摘要"
  - "開發者遇到的問題：同一次 Ollama 請求結合結構化 JSON 輸出與 tool calling，會產生格式錯誤或漏掉工具呼叫；解法是將文件萃取與需工具執行的對話分開"
  - "記憶體需求：26B 全精度約 58GB；小模型混合精度版約 4–5GB，原文認為可在相容的手機與平板離線部署"
tags: [on-device-ai, local-llm, healthcare-ai, privacy, medgemma]
topics: [foundation_models.open_weights, engineering.inference, security]
importance: 3
novelty: 3
insight_quality: 4
insight_type: pattern
deep_dive_candidate: false
deep_dive_approved: false
---

## Forget uploading your medical records to ChatGPT — Google's new AI can run entirely offline

病歷不上傳雲端，用本地模型在 Mac 上整理血檢與報告。

**Why** 原文指出，許多人不願把病歷上傳到 ChatGPT 或 Claude，本地執行是一種折衷方案。

**How** 開發者 Ashutosh Shrivastava 的 KinDesk 以 Ollama 執行 MedGemma 2 的 26B 模型，後端為 FastAPI 與 SQLite，前端為 React 19，並包成小於 2MB 的原生 Swift App；每位家人使用獨立資料庫，病患隔離由後端強制執行。

**What** MedGemma 2 有 4B（行動與邊緣裝置）與 26B 混合專家兩版，已驗證 128K context。Google 估計 26B 全精度約需 58GB 推論記憶體，小模型混合精度版約 4–5GB，可望在相容的手機與平板離線運作。原文提醒 MedGemma 2 須經獨立驗證，不可直接用於診斷或治療建議。

### 重點
- KinDesk 在 Mac 本地以 Ollama 執行 26B 模型，可解析血液檢查、掃描與臨床文件，追蹤指標變化並產生就診摘要
- 開發者遇到的問題：同一次 Ollama 請求結合結構化 JSON 輸出與 tool calling，會產生格式錯誤或漏掉工具呼叫；解法是將文件萃取與需工具執行的對話分開
- 記憶體需求：26B 全精度約 58GB；小模型混合精度版約 4–5GB，原文認為可在相容的手機與平板離線部署

**原文：** [tomsguide-chatgpt](https://www.tomsguide.com/ai/forget-uploading-your-medical-records-to-chatgpt-googles-new-ai-can-run-entirely-offline)

---

### 📄 原文內容

<details>
<summary>點此展開 / 收合</summary>

Just days after Google released MedGemma 2, developer Ashutosh Shrivastava published a guide to building a tmedical record managemen application that runs entirely offline on a Mac. For those struggling with the idea of uploading their medical records to ChatGPT or even Claude , this might be a compromise worth trying. Called KinDesk, the application processes blood tests, medical scans and clinical documents, tracks changes in lab results over time and generates printable summaries for doctor appointments. Built on Gemma 4, MedGemma 2 comes in two variants, a smaller 4B model intended for mobile and edge devices and a 26B mixture-of-experts model with approximately 4 billion active parameters per token. Both models have been validated at 128,000 tokens of context, making it possible to process extensive patient histories. Google has also expanded support for medical imaging to include mammograms, ultrasound images and electrocardiograms, while the smaller model supports medical audio and dictation transcription. Building a private medical AI (Image credit: Getty Images) Shrivastava runs the unquantized 26B model through Ollama , with a FastAPI backend, SQLite database and React 19 interface packaged in a native Swift application weighing less than 2MB, excluding the model and its dependencies. Each family member has a separate record database, with patient isolation enforced by the backend rather than through instructions given to the model. Password-protected PDFs are decrypted in memory, and the application standardizes 88 common biomarkers and supports exporting records using the HL7 FHIR R4 healthcare interoperability standard. Shrivastava encountered a problem when combining structured JSON output and tool calling in a single Ollama API request, which resulted in malformed JSON or missing tool calls. He addressed this by separating document extraction from conversations that require tool execution. Clinical calculations are handled by deterministic Python functions, while model-generated Python code runs in a macOS sandbox that blocks network access, file writes and access to stored medical records. Running medical AI on a smartphone (Image credit: Vitaly Garie v from Unsplash) Google estimates that the full-precision 26B model requires approximately 58GB of inference memory, compared with 18GB for the uncompressed smaller model. A mixed-precision build of the smaller model brings that requirement down to approximately 4GB to 5GB, making offline deployment feasible on compatible smartphones and tablets. The models are available through Ollama , Hugging Face, MLX and llama.cpp, with Google also providing preconverted checkpoints for mobile development through LiteRT-LM. Final thoughts Users interested in building their own healthcare applications can access Google's MedGemma documentation and adapt the models for their own workloads. Google cautions that MedGemma 2 requires independent validation before clinical deployment and is not intended to provide diagnoses or treatment recommendations directly to patients. KinDesk is similarly intended for record organization and appointment preparation, rather than clinical decision-making. AI is not a substitute for a human doctor. More from Tom's Guide I let ChatGPT plan my Elf on the Shelf mischief — these 5 ideas are genius I gave ChatGPT Dots 5 things I've been putting off all year — here's what happened I asked ChatGPT and Claude to speed up my home Wi-Fi — here's which one actually worked

</details>
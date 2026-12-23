<div align="center">

# Varad Hajare

**Applied ML & Full-Stack AI Systems**
<br>
<sub>Computer Engineering @ AISSMS Pune (SPPU) &nbsp;·&nbsp; Shipping end-to-end AI systems from data pipeline to deployed product</sub>

<br><br>

<a href="mailto:work.varadhajare@gmail.com"><img src="https://img.shields.io/badge/Email-1E293B?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://www.linkedin.com/in/varad-hajare-420b2b321"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://leetcode.com/u/VaradHajare/"><img src="https://img.shields.io/badge/LeetCode-1E293B?style=for-the-badge&logo=leetcode&logoColor=FFA116" alt="LeetCode"/></a>
<a href="https://www.hackerrank.com/profile/varadhajare02"><img src="https://img.shields.io/badge/HackerRank-1E293B?style=for-the-badge&logo=hackerrank&logoColor=2EC866" alt="HackerRank"/></a>

</div>

---

## About

I design and ship machine learning and full-stack AI software end to end—combining model training, rigorous evaluation, and systems engineering into deployed products. My work spans multi-tenant SaaS platforms, local-first voice and computer-use agents, hybrid citation-backed RAG, graph-based AML analytics, autonomous AutoML pipelines, and edge-quantized computer vision.

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>
        <a href="https://github.com/VaradHajare/candor">Candor</a>
        &nbsp;·&nbsp;
        <a href="https://candor-beta.vercel.app"><sub>Live Demo ↗</sub></a>
      </h3>
      <p><sub><b>Technical Hiring, Assessment &amp; Integrity Platform</b></sub></p>
      <p>
        Multi-tenant SaaS unifying campus intake &amp; PDF/DOCX resume screening, sandboxed multi-language DSA &amp; ephemeral SQL assessments, built-in WebRTC video &amp; Group Discussion rooms, a real-time Yjs CRDT Monaco IDE, a private AI Interviewer Co-Pilot, explainable 0–100 integrity playback, and a Rust/Tauri lockdown desktop client.
      </p>
      <p><sub><b>Highlights:</b> 14/14 sandbox security &amp; grading tests · Isolated Docker/local code &amp; SQL runners</sub></p>
      <p><code>Next.js</code> <code>TypeScript</code> <code>Prisma</code> <code>PostgreSQL</code> <code>WebRTC</code> <code>Yjs</code> <code>Tauri</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>
        <a href="https://github.com/VaradHajare/voxroute">VoxRoute</a>
      </h3>
      <p><sub><b>Local-First Voice &amp; Computer-Use Agent for Windows</b></sub></p>
      <p>
        Private, offline-capable voice control and step-by-step GUI automation where speech recognition (<code>faster-whisper</code>) and local LLMs (<code>Ollama</code>) run entirely on-device—nothing leaves your PC. Reads live window trees via Windows UI Automation &amp; OCR, routes typed actions across apps, browser, media, and dev workflows, and enforces a default-deny confirmation gate with undo.
      </p>
      <p><sub><b>Highlights:</b> 77 typed actions · 100% on-device privacy · Default-deny safety gate</sub></p>
      <p><code>Python</code> <code>faster-whisper</code> <code>Ollama</code> <code>UI Automation</code> <code>OCR</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>
        <a href="https://github.com/VaradHajare/Lumina-AI-Multi-Source-RAG-Chat-Agent">Lumina AI: Multi-Source RAG Chat Agent</a>
        &nbsp;·&nbsp;
        <a href="https://lumina-ai-rho-tawny.vercel.app"><sub>Live Demo ↗</sub></a>
      </h3>
      <p><sub><b>Browser-Native Hybrid RAG &amp; Study Workspace</b></sub></p>
      <p>
        Citation-backed workspace for chatting with PDFs, web articles, and YouTube videos. Runs client-side hybrid retrieval fusing dense embeddings and BM25 via Reciprocal Rank Fusion (RRF), streams cited answers through Vercel Functions with <code>AbortController</code> cancellation and highlighted source passages, and generates flashcards &amp; scored quizzes.
      </p>
      <p><sub><b>Highlights:</b> Quantitative eval harness (<code>hit@k</code> + LLM citation judge) · 40 Vitest tests</sub></p>
      <p><code>React</code> <code>Vite</code> <code>OpenRouter API</code> <code>Vercel Functions</code> <code>pdfjs-dist</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>
        <a href="https://github.com/VaradHajare/Forest-Fire-Detection-using-Deep-Learning">Forest Fire Detection using Deep Learning</a>
        &nbsp;·&nbsp;
        <a href="https://forest-fire-detection-using-deep-learning.streamlit.app/"><sub>Live Demo ↗</sub></a>
      </h3>
      <p><sub><b>Calibrated &amp; Edge-Quantized Computer Vision</b></sub></p>
      <p>
        End-to-end PyTorch wildfire classifier with custom Residual+SE and Multi-Scale Residual+CBAM CNNs alongside fine-tuned ResNet18. Validated with zero-shot external OOD evaluation, sunlight/sunset false-alarm stress tests, post-hoc temperature calibration, Grad-CAM/EigenCAM heatmaps, and Hugging Face Hub checkpoints.
      </p>
      <p><sub><b>Highlights:</b> 98.95% test acc (100% fire recall) · 97.58% zero-shot OOD · 5.2× ONNX INT8 speedup</sub></p>
      <p><code>PyTorch</code> <code>ONNX Runtime</code> <code>Grad-CAM</code> <code>Streamlit</code> <code>Hugging Face</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>
        <a href="https://github.com/VaradHajare/Graph-Based-Money-Muling-Detection-and-Analysis">Graph-Based Money Muling Detection and Analysis</a>
        &nbsp;·&nbsp;
        <a href="https://graph-based-money-muling-detection-zeta.vercel.app/"><sub>Live Demo ↗</sub></a>
      </h3>
      <p><sub><b>Financial Crime &amp; AML Graph Analytics</b></sub></p>
      <p>
        Full-stack AML web app building a directed temporal transaction graph from CSV exports to detect 3–5 hop mule cycles, smurfing fan-in/fan-out networks, and layered shell chains. Pairs deterministic, rule-explained 0–100 suspicion scoring and a custom HTML5 Canvas force-directed graph explorer with Groq &amp; Gemini investigative reports.
      </p>
      <p><sub><b>Highlights:</b> Deterministic 0–100 scoring · Zero-library custom Canvas force layout</sub></p>
      <p><code>TypeScript</code> <code>Next.js</code> <code>Graph Algorithms</code> <code>Groq API</code> <code>Gemini API</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>
        <a href="https://github.com/VaradHajare/Kaggle-Autopilot">Kaggle Autopilot</a>
      </h3>
      <p><sub><b>Autonomous End-to-End AutoML Agent</b></sub></p>
      <p>
        LLM-driven agent entering Kaggle competitions end to end from just a competition URL across 9 phases: ingestion, leakage-aware EDA, feature engineering, LLM-ranked model selection, Optuna-tuned cross-validation, ensembling (hill-climbing, rank-average, stacking), submission, and iterative refinement.
      </p>
      <p><sub><b>Highlights:</b> Resumable Pydantic <code>RunState</code> · Strict in-fold encoding · 80% CI coverage gate</sub></p>
      <p><code>Python</code> <code>LightGBM</code> <code>XGBoost</code> <code>Optuna</code> <code>Pydantic</code> <code>Gemini API</code></p>
    </td>
  </tr>
</table>

---

## Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | `Python` `TypeScript` `JavaScript` `C++` `SQL` |
| **ML & AI** | `PyTorch` `Scikit-learn` `XGBoost` `LightGBM` `ONNX Runtime` `Optuna` `Transformers` `faster-whisper` `SHAP` |
| **Full-Stack & Realtime** | `Next.js` `React` `Vite` `Tailwind CSS` `Node.js` `Express.js` `FastAPI` `Django` `Flask` `WebRTC` `Yjs` |
| **Data & Infrastructure** | `PostgreSQL` `Prisma` `MongoDB` `Supabase` `AWS` `Vercel` `Docker` `Tauri` `Git` `GitHub Actions` |
| **LLM Ecosystem** | `Ollama` `OpenRouter API` `Groq API` `Gemini API` `Anthropic` `AWS Bedrock` |

---

## Other Projects

| Project | Stack | Summary |
| :--- | :--- | :--- |
| [**Nimbus**](https://github.com/VaradHajare/Nimbus-LAN-Based-SaaS-Cloud-Notebook-IDE-with-Distributed-HDFS-Job-Logging) | `Python` `Flask` `JavaScript` | Self-hosted LAN browser notebook IDE executing Python, C++, Java, and SQL on a shared Flask server with session and job history tracking |
| [**AWS Bedrock Content Summarizer**](https://github.com/VaradHajare/AWS-Bedrock-Content-Summarizer) | `Python` `Streamlit` `AWS Bedrock` | Serverless PDF summarizer sending raw binary files directly to Claude 3.7 Sonnet via Boto3 Converse API without external OCR · [Article ↗](https://builder.aws.com/content/363R5qcNLtqFAe7phg72c0DZgGY/building-a-simple-content-summarizer-with-aws-bedrock-boto3-streamlit) |
| [**The Daily Stack**](https://github.com/VaradHajare/news-aggregator) | `React` `Express.js` | Newspaper-styled tech news aggregator fetching NewsAPI &amp; GNews with full-article scraping and multi-source cited summaries |
| [**Ship Tracker**](https://github.com/VaradHajare/ship-tracker) | `React` `Node.js` `Leaflet.js` | Real-time AIS vessel tracking over WebSocket plotting live positions, headings, and metadata on an interactive map · [Live Demo ↗](https://ship-tracker-dusky.vercel.app/) |
| [**Employee Attrition Predictor**](https://github.com/VaradHajare/employee-attrition-predictor) | `Django` `Scikit-learn` `Vercel` | ML classifier predicting HR attrition risk, deployed as a Django web application on Vercel · [Live Demo ↗](https://employee-attrition-predictor-virid.vercel.app/) |
| [**Galactic Typer 5000**](https://github.com/VaradHajare/Galactic-Typer-5000) | `C++` `Raylib` | Portable, open-source typing game built with C++ and Raylib |
| [**Baker's Precision App**](https://github.com/VaradHajare/BakersPrecisionApp) | `JavaScript` `Gemini API` | Converts vague baking measurements into precise units with a Gemini-powered chatbot for bakery queries |

---

## GitHub Activity

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=VaradHajare&show_icons=true&theme=tokyonight&bg_color=0D1117&border_color=30363D&border_radius=8&include_all_commits=true" height="175" alt="GitHub Stats"/>
  <img src="https://streak-stats.demolab.com/?user=VaradHajare&theme=tokyonight&background=0D1117&border=30363D&border_radius=8" height="175" alt="GitHub Streak"/>
</div>

<br>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=VaradHajare&theme=tokyonight&bg_color=0D1117&border_color=30363D&border_radius=8&area=true" width="100%" alt="GitHub Activity Graph"/>
</div>

---

<div align="center">
  <p>Open to internships, collaborations, and open-source work in applied ML and full-stack AI.</p>
  <p>
    <a href="mailto:work.varadhajare@gmail.com"><b>work.varadhajare@gmail.com</b></a>
    &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/in/varad-hajare-420b2b321"><b>LinkedIn</b></a>
    &nbsp;·&nbsp;
    <a href="https://github.com/VaradHajare"><b>GitHub</b></a>
  </p>
</div>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:0f172a,100:0e7490&text=Md.%20Usman%20Gani%20Joy&fontColor=ffffff&fontSize=44&fontAlignY=38&desc=Document%20AI%20%C2%B7%20On-device%20LLM%20agents%20%C2%B7%20Real-time%20pipelines&descAlignY=60&descSize=16" alt="Md. Usman Gani Joy" />
</p>

<p align="center">
  Backend & ML engineer at <strong>United Commercial Bank PLC</strong>, Dhaka.<br />
  I build AI that runs on a CPU, inside the building, on documents and languages most models handle badly.
</p>

<p align="center">
  <a href="https://joy-resume.vercel.app"><img src="https://img.shields.io/badge/Portfolio-0e7490?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/usman-gani-joy-975622120/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:usmanjoycse@gmail.com"><img src="https://img.shields.io/badge/Email-334155?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://huggingface.co/ujoy"><img src="https://img.shields.io/badge/Hugging%20Face-ffcc4d?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" /></a>
  <a href="https://orcid.org/0009-0003-9498-3828"><img src="https://img.shields.io/badge/ORCID-a6ce39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID" /></a>
  <a href="https://www.scopus.com/authid/detail.uri?authorId=59147592400"><img src="https://img.shields.io/badge/Scopus-e9711c?style=for-the-badge&logo=elsevier&logoColor=white" alt="Scopus" /></a>
</p>

<table align="center">
  <tr>
    <td align="center"><h3>6</h3>journal articles</td>
    <td align="center"><h3>58</h3>peer reviews<br /><sub>52 for IEEE Access</sub></td>
    <td align="center"><h3>14K+</h3>loan documents<br /><sub>read by my OCR pipeline</sub></td>
    <td align="center"><h3>423K+</h3>players mapped<br /><sub>across 326 sportsbooks</sub></td>
    <td align="center"><h3>19 ms</h3>fastest intent route<br /><sub>CPU only</sub></td>
  </tr>
</table>

---

## What I build

```mermaid
flowchart LR
    A[Scans, cheques,<br/>loan forms] --> B[OCR<br/>PaddleOCR · MinerU · RapidOCR]
    B --> C[Field extraction<br/>+ validation]
    U[Customer or staff<br/>English · Bangla · Banglish] --> R[Intent router<br/>19–82 ms]
    R --> G[LangGraph agent<br/>llama.cpp on CPU]
    C --> K[(Local RAG<br/>FAISS)]
    K --> G
    G --> O[Answer, filled form,<br/>or hand-off]
```

Nothing in that diagram calls an external API. The models are small, quantized, and run on the bank's own CPUs. Most of my work is making that fast and accurate enough to replace manual entry. One example: a hybrid MinerU + RapidOCR pass raised insurance-form accuracy from **78.6% to 90.7%**.

---

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/joypciu/architecture-guide">architecture-guide</a></h3>
      An agent small enough to read in one sitting: instructions, tools, skills, and an observe-only log, run on MiniCPM5-2B.<br /><br />
      <code>agents</code> <code>llama.cpp</code> <code>Python</code>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/joypciu/tinyslm">tinyslm</a></h3>
      A ~4.4M-parameter language model trained from scratch, with long-context retrieval and a parallel research swarm.<br /><br />
      <code>PyTorch</code> <code>SLM</code> <code>retrieval</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/joypciu/slm_ocr_agent">slm_ocr_agent</a></h3>
      A local document workspace: ask questions, pull out fields, and run OCR without sending a page off the machine.<br /><br />
      <code>OCR</code> <code>document AI</code> <code>local LLM</code>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/joypciu/llm_finetune_bangla">llm_finetune_bangla</a></h3>
      LoRA fine-tune of Qwen2.5-0.5B on SentiGOLD for Bangla sentiment analysis.<br /><br />
      <code>LoRA</code> <code>Bangla NLP</code> <code>Qwen</code>
    </td>
  </tr>
</table>

More: [Plex](https://github.com/joypciu/mcp-gguf-agent) (self-improving agent swarm on local GGUF models) · [academic-research-assistant](https://github.com/joypciu/academic-research-assistant) (RAG over papers with section-aware citations) · [sports_data_real_time_fetch](https://github.com/joypciu/sports_data_real_time_fetch) (live odds ingestion) · [smart_auth_with_kubernate_redis](https://github.com/joypciu/smart_auth_with_kubernate_redis) (JWT/OAuth with Redis rate limits on Kubernetes)

**In progress, not public yet:** **Minnow**, an offline English / Bangla / Banglish assistant for an 8 GB laptop, and **Ember**, a CPU vision-agent model trained from scratch.

---

## Experience

**United Commercial Bank PLC** · Backend Engineer, AI, ML & Data Science · *Jul 2026 – present*<br />
Document AI for SME loans, an on-premises banking assistant with guest, customer, and staff modes, and an offline trilingual voice router (800/800 routed correctly).

**Eternity Labs** · Data Engineer · *Jun 2025 – Jul 2026*<br />
Real-time odds and stats ingestion with Playwright and CDP, a PostgreSQL entity map for 423K+ players, 73K+ teams, and 921 leagues, the SQLite → PostgreSQL 17 migration, and a DuckDB stats pipeline over 22+ leagues.

**Automation LAB** · ML & AI Consultant · *Feb 2023 – May 2025*<br />
Explainable churn models in Keras and time-series forecasting with Random Forest and LightGBM.

<details>
<summary><b>Earlier</b></summary>
<br />
<b>Alchemy Software Limited</b> · .NET intern · <i>Nov 2020 – Jan 2021</i>. ASP.NET Core APIs, Entity Framework, SQL Server.
</details>

---

## Research

| Year | Paper | Venue |
| --- | --- | --- |
| 2026 | [AdaptiveSSL: semi-supervised classification via adaptive uncertainty calibration and dynamic labeling](https://doi.org/10.1007/s10115-025-02634-9) | Knowledge and Information Systems · Springer |
| 2025 | [Attention-enhanced LSTM for temperature and rainfall forecasting in Bangladesh](https://doi.org/10.1007/s00704-025-05858-5) | Theoretical and Applied Climatology · Springer |
| 2025 | [Adaptive multi-scale attention for energy and resource forecasting](https://doi.org/10.1016/j.prime.2025.101070) | e-Prime · Elsevier |
| 2025 | [Bangla news classification with BERT and FastText](https://doi.org/10.1080/1206212X.2025.2495288) | Int. J. of Computers and Applications · T&F |
| 2025 | [Hybrid ML model for EV charging infrastructure](https://doi.org/10.1080/1206212X.2025.2566059) | Int. J. of Computers and Applications · T&F |
| 2024 | [Hybrid churn prediction with explainable AI for streaming retention](https://doi.org/10.1109/ACCESS.2024.3401247) | IEEE Access |

<details>
<summary><b>Chapter, preprint, and reviewing</b></summary>
<br />

- **Book chapter:** [Attention-driven ensemble learning for diabetes prediction in data-scarce settings](https://doi.org/10.1007/978-3-032-11335-1_10). Springer CCIS, 2025.
- **Preprint:** [Wavelet-enhanced neural ODE and graph attention for energy forecasting](https://doi.org/10.48550/ARXIV.2507.10132). arXiv, 2025.
- **Reviewer:** 58 verified reviews for IEEE Access (52), Theoretical and Applied Climatology, Scientific Reports, IEEE TCSS, and IJEST. [Web of Science](https://www.webofscience.com/wos/author/record/KGM-1915-2024)

</details>

---

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,fastapi,postgres,redis,docker,kubernetes,nginx,githubactions,linux&perline=10" alt="Python, PyTorch, FastAPI, PostgreSQL, Redis, Docker, Kubernetes, Nginx, GitHub Actions, Linux" />
</p>

LangGraph · LangChain · llama.cpp · Ollama · FAISS · LoRA · PaddleOCR · MinerU · RapidOCR · scikit-learn · LightGBM · DuckDB · Playwright · Pytest

<details>
<summary><b>Education and certificates</b></summary>
<br />

- **M.Sc. CSE**, East Delta University, 2024. CGPA 3.83 / 4.00
- **B.Sc. CSE**, Port City International University, 2020. CGPA 3.86 / 4.00
- PostgreSQL for Everybody (University of Michigan) · Google IT Support · Cross-platform mobile apps (Government of Bangladesh) · Think in a Redux Way
- Competitive programming: [BeeCrowd 141917](https://judge.beecrowd.com/en/profile/141917) · [Kaggle](https://www.kaggle.com/joy11117)

</details>

<img src="https://capsule-render.vercel.app/api?type=waving&height=90&color=0:0e7490,100:0f172a&section=footer" width="100%" alt="" />

<div align="center">

# Mohammad Jaffer Hussin

### AI/ML & Full-Stack Builder : RAG, Retrieval Systems & Applied ML

Python • PyTorch • Scikit-Learn • FastAPI • React • Docker • SQL

[![Email](https://img.shields.io/badge/Email-Contact_Me-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:mohammad.jaffer.hussin@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohammad-jaffer-hussin-614674315/)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat&logo=leetcode&logoColor=white)](https://leetcode.com/u/WSlEWkokBX/)
[![CodeChef](https://img.shields.io/badge/CodeChef-5B4638?style=flat&logo=codechef&logoColor=white)](https://www.codechef.com/users/rich_coast_83)

</div>

---

### About

B.Tech AI & ML undergraduate at **Dwarkadas J. Sanghvi College of Engineering (Mumbai)** building **source-grounded LLM systems and end-to-end ML applications**. I focus on hybrid retrieval, answer verification, failure-mode evaluation, and shipping usable full-stack products with real latency and accuracy benchmarks.

---

### Currently Building

> **Click the arrow to expand and view more details.**

<details>
<summary>▶ <strong>Outbound — Source-Grounded Masters Eligibility & Admissions Engine</strong></summary>

<br>

**Links:** [GitHub Repo](https://github.com/momojaffer1804/Outbound) · [Live Demo](https://outbound-3i53.onrender.com/)

A full-stack, source-grounded admissions engine automating multi-country graduate eligibility checks (TUM, RWTH Aachen, KAIST) by verifying official university rules against third-party aggregator claims.

* Built an end-to-end **FastAPI + React** application containerized with **Docker** (`docker-compose`), replacing manual multi-portal checks.
* Engineered a two-stage **hybrid retrieval pipeline**: BM25 + MiniLM dense embeddings fused via RRF (`k=60`), reranked with a `ms-marco-MiniLM-L-6-v2` cross-encoder (lifting **MRR from 0.77 to 0.87** and reaching **87.5% Recall@5** on 32 hand-labeled queries; dense-only achieved **93.8% Recall@5**).
* Implemented **tier-aware conflict detection** that flags contradictions between aggregators (Yocket, MyGermanUniversity) and official university criteria, injecting verified warnings into a **Groq-powered assistant**.
* Added an **SQLite cache** (24h TTL, stale-while-revalidate), cutting mean lookup latency from **~4.7s (live scrape) to ~1ms** over 100 requests, paired with a GitHub Actions scraper drift monitor.

**Stack:** Python • FastAPI • React • SQLite • Docker • BM25 • Sentence Embeddings • Cross-Encoders • Groq API

</details>

---

### Selected Projects

> **Click the arrows to expand each project and view architecture, metrics, and links.**

<details>
<summary>▶ <strong>Groundwork — Retrieval-First Grounded QA for Research Papers</strong></summary>

<br>

**Links:** [GitHub Repo](https://github.com/momojaffer1804/groundwork) · [Live Demo](https://groundwork-momo.streamlit.app/)

An extractive-first QA system over research papers designed to refuse answering when the source text does not support a claim.

* Diagnosed a failure mode in retrieval-free extractive QA producing confidently wrong answers; redesigned as a retrieval-first pipeline, reducing average query latency from **16.7s to 1.7s**.
* Built a two-stage retrieval pipeline using **BGE-Small** (`bge-small-en-v1.5`) bi-encoder retrieval followed by **BGE-Reranker-v2-M3** cross-encoder reranking before `DeBERTa-v3-base-squad2` extraction and `Flan-T5-small` synthesis fallback.
* Benchmarked and calibrated confidence thresholds on **30 hand-labeled evaluation questions across 3 papers** (23 answerable + 7 adversarial unanswerable), achieving **85.7% unanswerable refusal** and **70.0% overall accuracy**.
* Added verbatim answer-verification safeguards and documented a residual failure mode where reader confidence remains unreliable when multiple plausible values appear close together in source text.

**Stack:** Python • FastAPI • Streamlit • Docker • BGE-Small • BGE-Reranker-v2-M3 • DeBERTa-v3 • Flan-T5

</details>

<br>

<details>
<summary>▶ <strong>Cognify — Alzheimer's Risk Prediction & Explainability</strong></summary>

<br>

**Links:** [GitHub Repo](https://github.com/momojaffer1804/Cognify) · [Live Demo](https://cognify1.streamlit.app/)

An end-to-end clinical ML pipeline for Alzheimer's disease risk assessment with per-patient explainability and automated reporting.

* Trained and evaluated models on **2,149 patient records** using leakage-free preprocessing and `class_weight='balanced'` to handle mild (65/35) class imbalance without synthetic oversampling.
* Reduced the feature set from **33 to 10 features** via XGBoost feature importance, improving model accuracy by **2%** while simplifying inference.
* Tuned an **XGBoost** classifier with `GridSearchCV`, achieving **95% accuracy**, **94% recall**, **91% precision**, and **93% F1-score (AD)**.
* Integrated **SHAP** for per-patient prediction explanations and deployed an interactive **Streamlit** app with automated PDF report generation.

**Stack:** Python • Pandas • Scikit-Learn • XGBoost • SHAP • Streamlit

</details>

<br>

<details>
<summary>▶ <strong>Artifact — Real vs AI-Generated Image Detection & Domain Shift Study</strong></summary>

<br>

**Links:** [GitHub Repo](https://github.com/momojaffer1804/Artifact)

A PyTorch computer vision pipeline distinguishing real vs. synthetic images, focused on measuring out-of-distribution (OOD) generalization across unseen image generators.

* Trained on the **120,000-image CIFAKE dataset** (100k train / 20k test), building a custom CNN baseline (**92.44% validation accuracy**, **94.14%** regularized) and benchmarking against **ResNet18** transfer learning.
* Conducted an OOD generalization study on **600 unseen Midjourney & real images** (**64.17% accuracy**, **45% FAKE recall**), demonstrating how models overfit to generator-specific artifacts rather than general synthetic traits.
* Used **Grad-CAM** for spatial error inspection and **Weights & Biases (W&B)** for experiment tracking, packaged with **Docker**.

**Stack:** Python • PyTorch • CNNs • ResNet18 • Grad-CAM • Weights & Biases • Docker

</details>

---

### Technical Focus

| Category | Technologies |
| --- | --- |
| **Languages** | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat&logo=postgresql&logoColor=white) ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) |
| **AI / ML & Retrieval** | ![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/-XGBoost-337AB7?style=flat) ![HuggingFace](https://img.shields.io/badge/-Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black) |
| **Backend & Frontend** | ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/-React-61DAFB?style=flat&logo=react&logoColor=black) ![Streamlit](https://img.shields.io/badge/-Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white) ![SQLite](https://img.shields.io/badge/-SQLite-003B57?style=flat&logo=sqlite&logoColor=white) |
| **Explainability & Tracking** | ![SHAP](https://img.shields.io/badge/-SHAP-8A2BE2?style=flat) ![Grad-CAM](https://img.shields.io/badge/-Grad--CAM-8A2BE2?style=flat) ![W&B](https://img.shields.io/badge/-Weights%20%26%20Biases-FFBE00?style=flat&logo=weightsandbiases&logoColor=black) |
| **Data & Infra** | ![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat&logo=numpy&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/-Git-F05032?style=flat&logo=git&logoColor=white) |

---

### Education

**Dwarkadas J. Sanghvi College of Engineering, Mumbai**  
B.Tech in Artificial Intelligence & Machine Learning *(2024 – 2028)* · GPA: **8.75** (till 4th Sem)

---

### GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=momojaffer1804&show_icons=true&theme=default" width="48%" />
<img src="https://github-readme-streak-stats.herokuapp.com/?user=momojaffer1804&theme=default" width="48%" />

</div>

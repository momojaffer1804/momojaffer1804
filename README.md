<div align="center">

# Mohammad Jaffer Hussin

### AI/ML Student building machine learning systems

Python • PyTorch • Scikit-learn • Computer Vision • NLP/LLMs • Model Deployment

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat\&logo=linkedin\&logoColor=white)](https://www.linkedin.com/in/mohammad-jaffer-hussin-614674315/)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat\&logo=leetcode\&logoColor=white)](https://leetcode.com/u/WSlEWkokBX/)
[![CodeChef](https://img.shields.io/badge/CodeChef-5B4638?style=flat\&logo=codechef\&logoColor=white)](https://www.codechef.com/users/rich_coast_83)


</div>

---

### About

I build machine learning projects with a focus on understanding model behavior, evaluating failure modes, and moving from experimentation toward usable systems.

My current interests include machine learning, deep learning, information retrieval, computer vision, NLP, and applied AI.

---

### Currently Building

> **Click the arrows to expand each project and view more details.**

<details>
<summary>▶ <strong>Groundwork — Retrieval-First Extractive QA</strong></summary>

<br>

A question-answering system designed around a failure mode identified in extractive QA: retrieval-free extraction can produce confidently incorrect answers when the relevant evidence is not constrained first.

* Identified and quantified the failure mode of retrieval-free extractive QA.
* Designed a retrieval-first pipeline to narrow the evidence available to the extractive reader.
* Implemented two-stage retrieval using **BGE-Small** embeddings followed by **BGE-Reranker-v2-M3** cross-encoder reranking.
* Calibrated confidence thresholding against **50 hand-labeled evaluation questions** to reduce unsupported answers.
* Designed an **answerability-aware routing mechanism** to distinguish extractive questions from synthesis queries.
* The system is designed to prevent extractive readers from responding to questions beyond their capabilities.

**Stack:** Python • BGE-Small • BGE-Reranker-v2-M3 • Embeddings • Cross-Encoders • Information Retrieval • NLP

</details>

<br>

<details>
<summary>▶ <strong>Parkinson's Detection System — Multimodal ML</strong></summary>

<br>

A project currently being developed to investigate Parkinson's disease detection using **speech and video** as input modalities.

* Exploring machine learning approaches for **audio and video-based analysis**.
* Working toward separate modality-specific pipelines for the two input types.
* Investigating how information from different modalities can be combined for Parkinson's detection.
* The project is currently in development; model architecture, evaluation results, and final implementation are not yet finalized.

**Current Focus:** Audio • Video • Feature Extraction • Machine Learning • Deep Learning • Multimodal Learning

</details>

---

### Selected Projects

> **Click the arrows to expand each project and view more details.**

<details>
<summary>▶ <strong>Cognify — Alzheimer's Risk Prediction</strong></summary>

<br>

A machine learning system for Alzheimer's disease risk prediction using clinical data.

* Worked with **2,149 patient records**.
* Reduced the feature set from **33 to 10 features** using feature importance.
* Used **SMOTE** to address class imbalance.
* Tuned an **XGBoost** classifier using GridSearchCV.
* Achieved **94% F1 score** after tuning.
* Used **SHAP** for model explainability and individual prediction analysis.
* Built an interactive **Streamlit** application for the prediction workflow.

**Stack:** Python • Pandas • Scikit-learn • XGBoost • SHAP • SMOTE • Streamlit

</details>

<br>

<details>
<summary>▶ <strong>Artifact — Real vs AI-Generated Image Detection</strong></summary>

<br>

A computer vision project for distinguishing real images from AI-generated images using the CIFAKE dataset.

* Built a binary classification pipeline using the **60,000-image CIFAKE dataset**.
* Developed a **3-layer custom CNN** baseline.
* Achieved an initial baseline accuracy of **88.18%**.
* Compared the baseline against a **ResNet18** backbone using transfer learning.
* Conducted a generalization-gap evaluation using images from generators not seen during training.
* Used the evaluation to investigate whether the model learned general synthetic-image characteristics or generator-specific artifacts.
* Tracked training experiments and metrics using **Weights & Biases**.

**Stack:** Python • PyTorch • CNNs • ResNet18 • Transfer Learning • Computer Vision • W&B

</details>

---

### Technical Focus

| Category                | Technologies                                                                                                                                                                                                                                                                                    |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Languages**           | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat\&logo=python\&logoColor=white) ![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat\&logo=postgresql\&logoColor=white)                                                                                                   |
| **Deep Learning**       | ![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat\&logo=pytorch\&logoColor=white) ![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat\&logo=numpy\&logoColor=white) ![OpenCV](https://img.shields.io/badge/-OpenCV-5C3EE8?style=flat\&logo=opencv\&logoColor=white) |
| **Machine Learning**    | ![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat\&logo=scikitlearn\&logoColor=white) ![XGBoost](https://img.shields.io/badge/-XGBoost-337AB7?style=flat)                                                                                                           |
| **NLP and LLMs**        | ![HuggingFace](https://img.shields.io/badge/-Hugging%20Face-FFD21E?style=flat\&logo=huggingface\&logoColor=black) ![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat)                                                                                                       |
| **Explainability**      | ![SHAP](https://img.shields.io/badge/-SHAP-8A2BE2?style=flat) ![Grad-CAM](https://img.shields.io/badge/-Grad--CAM-8A2BE2?style=flat)                                                                                                                                                            |
| **Experiment Tracking** | ![W\&B](https://img.shields.io/badge/-Weights%20%26%20Biases-FFBE00?style=flat\&logo=weightsandbiases\&logoColor=black)                                                                                                                                                                         |
| **Data Handling**       | ![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat\&logo=pandas\&logoColor=white) ![Matplotlib](https://img.shields.io/badge/-Matplotlib-11557C?style=flat\&logo=plotly\&logoColor=white)                                                                                         |
| **Deployment**          | ![Streamlit](https://img.shields.io/badge/-Streamlit-FF4B4B?style=flat\&logo=streamlit\&logoColor=white) ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat\&logo=fastapi\&logoColor=white)                                                                                     |
| **Compute and Data**    | ![Colab](https://img.shields.io/badge/-Google%20Colab-F9AB00?style=flat\&logo=googlecolab\&logoColor=white) ![Kaggle](https://img.shields.io/badge/-Kaggle-20BEFF?style=flat\&logo=kaggle\&logoColor=white)                                                                                     |
| **Version Control**     | ![Git](https://img.shields.io/badge/-Git-F05032?style=flat\&logo=git\&logoColor=white) ![GitHub](https://img.shields.io/badge/-GitHub-181717?style=flat\&logo=github\&logoColor=white)                                                                                                          |

---

### Engineering Focus

* Building reproducible machine learning workflows
* Evaluating model behavior beyond a single accuracy score
* Investigating generalization and model failure modes
* Using retrieval and reranking to improve information-grounded QA
* Applying explainability to inspect model predictions
* Tracking experiments and comparing model approaches systematically

---

### Education

**Dwarkadas J. Sanghvi College of Engineering**
B.Tech — Artificial Intelligence & Machine Learning


---

### Problem Solving

[![LeetCode](https://img.shields.io/badge/LeetCode-Profile-FFA116?style=flat\&logo=leetcode\&logoColor=white)](https://leetcode.com/u/WSlEWkokBX/)
[![CodeChef](https://img.shields.io/badge/CodeChef-Profile-5B4638?style=flat\&logo=codechef\&logoColor=white)](https://www.codechef.com/users/rich_coast_83)

---

### GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=momojaffer1804&show_icons=true&theme=default" width="48%" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=momojaffer1804&theme=default" width="48%" />

</div>

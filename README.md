<div align="center">

# Piyush Madheshiya

**Machine Learning · AI Systems · Computational Biology**

B.Tech, Electronics & Communication Engineering  
IIITDM Jabalpur (2024–2028)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/piyush-madheshiya-62aa78340/)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/piyushmadheshiya)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:piyushmadheshiyawork@gmail.com)
[![Repositories](https://img.shields.io/badge/Repositories-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/stackSentinel-32?tab=repositories)

<!--[![Codeforces](https://img.shields.io/badge/Codeforces-445F9D?style=flat-square&logo=codeforces&logoColor=white)](https://codeforces.com/profile/optimus_sm_08)-->
[![CodeChef](https://img.shields.io/badge/CodeChef-5B4638?style=flat-square&logo=codechef&logoColor=white)](https://www.codechef.com/users/codo_demono)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/u/optimus_sm_08)
[![X](https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/Piyushsm08)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/piyush_ms_08)

![Profile Views](https://komarev.com/ghpvc/?username=stackSentinel-32&color=blueviolet&style=flat-square&label=PROFILE+VIEWS)

</div>

---

## 👨‍💻 About Me

I'm an ECE undergraduate at IIITDM Jabalpur interested in machine learning, computational biology, and the engineering behind reliable AI systems.

My work ranges from 3D medical image registration and protein mutation ranking to retrieval-augmented generation, real-time inference, and scalable data pipelines.

I enjoy working on the parts that are easy to overlook: how data is split, how models are evaluated, why a pipeline is slow, and what happens when a system fails.

- Currently exploring protein language models, transcriptomics, efficient deep learning, and reliable agentic systems.
- Interested in the intersection of artificial intelligence, biology, mathematics, and engineering.
- Building end-to-end ML systems, from data preprocessing and experimentation to deployment and monitoring.
- Open to research collaborations, AI/ML internships, and open-source contributions.

---

## Open Source Contributions

**Merged upstream contributions**

| Pull request | Contribution |
| --- | --- |
| [skpro #1415](https://github.com/sktime/skpro/pull/1415) | Replaced approximate Geometric distribution energy calculations with closed-form, vectorized computations. |
| [skpro #1414](https://github.com/sktime/skpro/pull/1414) | Implemented the Arcsine distribution using SciPy, with parameter validation and numerical tests. |
| [sktime #12403](https://github.com/sktime/sktime/pull/12403) | Added reproducible usage examples for the LCSS time-series transformer. |

---

## 🔬 Research & Featured Projects

<table>
<tr>
<td width="50%" valign="top">

<h3>🧠 <a href="https://github.com/stackSentinel-32/DeepMedAlign">DeepMedAlign</a></h3>

<b>3D Multi-Modal Deformable Medical Image Registration</b>

CT-to-MRI brain alignment using a VoxelMorph 3D U-Net, differentiable spatial transformations, and GPU-accelerated inference.

<b>Key Results</b>

<ul>
<li>Mean brain-mask Dice: <b>0.9953 ± 0.0025</b> (v2), up from 0.965 (v1)</li>
<li><b>36 held-out</b> SynthRad 2023 test subjects from 180 total</li>
<li>Approximately <b>50 ms</b> GPU model inference</li>
<li>Memory-mapped data loading and mixed-precision training</li>
</ul>

<sub>Research use only; evaluated on brain CT–MRI data, not clinically validated.</sub>

<br><br>

<code>PyTorch</code> <code>CUDA</code> <code>VoxelMorph</code> <code>SimpleITK</code> <code>3D U-Net</code>

</td>
<td width="50%" valign="top">

<h3>🧬 <a href="https://github.com/stackSentinel-32/variantScout">VariantScout</a></h3>

<b>Multi-Modal Protein Mutation Fitness Prediction</b>

Combines protein language models, evolutionary conservation, structural information, and substitution scores to prioritize protein mutations.

<b>Key Results</b>

<ul>
<li><b>89.5% functional precision@10</b> vs. 63.7% random (Ridge + ESM-2 650M)</li>
<li>Mean Spearman correlation: <b>0.496</b></li>
<li><b>20 held-out ProteinGym proteins</b> with leave-one-protein-out cross-validation</li>
<li>Interactive mutation visualization and ranking</li>
</ul>

<sub>Retrospective benchmark; functional hits measure tolerance, not guaranteed improvement.</sub>

<br><br>

<code>ESM-2</code> <code>AlphaFold</code> <code>ProteinGym</code> <code>PyTorch</code> <code>Streamlit</code>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3>🧪 <a href="https://github.com/stackSentinel-32/lncRNA-Alzheimers-Biomarkers">lncSignal-AD</a></h3>

<b>Exploratory Alzheimer's Biomarker Research</b>

A reproducible research pipeline investigating long non-coding RNAs as potential biomarkers for Alzheimer's disease across blood and brain datasets.

<b>Key Results</b>

<ul>
<li><b>1,593 profiles</b> inventoried across four GEO datasets, including 587 sealed external profiles</li>
<li>342 shared blood lncRNA genes with 349 identical validated probe sequences</li>
<li>4,811 annotated brain lncRNA genes; <b>1,067 of 2,157 tested</b> associated with AD at BH FDR &lt; 5%</li>
<li>Internal <b>ROC-AUC: 0.7017</b> (chip-separated nested CV, 273 discovery samples)</li>
</ul>

<sub>No blood discovery probe passed the replication FDR threshold; independent external validation remains blocked.</sub>

<br><br>

<code>PyDESeq2</code> <code>scikit-learn</code> <code>SHAP</code> <code>Bioinformatics</code>

</td>
<td width="50%" valign="top">

<h3>🏥 <a href="https://github.com/stackSentinel-32/MediGuide">MediGuide</a></h3>

<b>Medical Report Question Answering with Page-Level Citations</b>

A document-scoped RAG system with authorized retrieval, asynchronous indexing, background summarization, and streaming responses linked to original PDF pages.

<b>Key Results</b>

<ul>
<li><b>93.8% reduction</b> in median upload-to-searchable latency (533 ms → 33 ms)</li>
<li>First report searchable in <b>229 ms</b> (previously 715 ms)</li>
<li>Event-driven background workers and page-level source verification</li>
<li>Multiple LLM provider integrations</li>
</ul>

<sub>Local benchmark on synthetic PDFs; median based on nine warm uploads. Not live LLM latency.</sub>

<br><br>

<code>FastAPI</code> <code>ChromaDB</code> <code>MongoDB</code> <code>Groq</code> <code>Ollama</code>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3>⚡ <a href="https://github.com/stackSentinel-32/fraud-stream">FraudStream</a></h3>

<b>Real-Time Fraud Detection &amp; Inference Monitoring</b>

An event-driven fraud detection system combining supervised classification, anomaly detection, and real-time monitoring.

<b>Key Results &amp; Features</b>

<ul>
<li><b>6.3 million</b> simulated transactions from the PaySim dataset</li>
<li>Reported LightGBM <b>ROC-AUC ≈ 0.99</b> and PR-AUC ≈ 0.72</li>
<li>Reported fraud recall ≈ 90% at threshold 0.5</li>
<li>Kafka streaming, Isolation Forest, inference latency and drift monitoring, and Dockerized AWS EC2 deployment</li>
</ul>

<sub>Repository-reported results on a simulated financial transaction dataset.</sub>

<br><br>

<code>Kafka</code> <code>LightGBM</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>AWS</code>

</td>
<td width="50%" valign="top">

<h3>🌍 <a href="https://github.com/stackSentinel-32/LifeCheckAi">LifeCheck AI</a></h3>

<b>Environmental Risk Intelligence for Indian Cities</b>

A full-stack dashboard combining regional groundwater estimates, air quality, outdoor conditions, maps, alerts, and a grounded AI assistant.

<b>Key Results &amp; Features</b>

<ul>
<li><b>108,511</b> historical groundwater samples cleaned into an offline feature store covering <b>20,127 borewells</b> across 31 states/UTs</li>
<li>LightGBM PM2.5 correction evaluated on 320,987 hourly records across 24 cities</li>
<li>PM2.5 temporal MAE reduced by <b>24.6%</b> (26.04 → 19.62 µg/m³)</li>
<li>Leave-one-city-out spatial CV MAE reduced by <b>14.7%</b> (25.92 → 22.10 µg/m³)</li>
</ul>

<sub>Regional model estimates and benchmark results; not a substitute for site-specific water testing.</sub>

<br><br>

<code>Next.js</code> <code>FastAPI</code> <code>LightGBM</code> <code>Parquet</code> <code>Leaflet</code>

</td>
</tr>
</table>

<sub>Reported metrics correspond to specific experimental and benchmark settings. See the individual repositories for evaluation methodology, reproducibility details, and limitations.</sub>

---

## 🎓 Education

### University of Tokyo — GCI World 2026

**Matsuo-Iwasawa Lab · Online Data Science Course**

Machine learning, statistical analysis, feature engineering, supervised and unsupervised learning, SQL, time-series analysis, and applied data science.

### IIITDM Jabalpur

**B.Tech — Electronics and Communication Engineering**

2024–2028

### NPTEL — Data Analytics with Python

**IIT Roorkee · Online Course**

---

## 🏆 Achievements & Certifications

| Achievement | Recognition |
|:---|:---|
| 🏆 **Flipkart GRiD 8.0 — Data Science** | Semifinalist · Top 1% among 165,730+ registrations |
| 🚦 **Flipkart GridLock 2.0** | Semifinalist · Advanced to the prototype phase among 16,000+ teams |
| 🌍 **Kaggle Titanic ML Competition** | Top 6% globally among 22,000+ participants |
| 💻 **Codeforces** | Pupil · Peak rating 1368 |
| 🧩 **LeetCode** | 300+ problems solved |

---

## 🛠️ Technical Stack

### Programming Languages

<p align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![MATLAB](https://img.shields.io/badge/MATLAB-E16737?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
</p>

### Machine Learning & Deep Learning

<p align="center">

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=for-the-badge)
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=for-the-badge&logoColor=black)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=for-the-badge&logo=ultralytics&logoColor=white)

</p>

### Computational Biology & Medical AI

<p align="center">

![AlphaFold](https://img.shields.io/badge/AlphaFold-4285F4?style=for-the-badge)
![ProteinGym](https://img.shields.io/badge/ProteinGym-6A1B9A?style=for-the-badge)
![Biopython](https://img.shields.io/badge/Biopython-009688?style=for-the-badge)
![SimpleITK](https://img.shields.io/badge/SimpleITK-0078D4?style=for-the-badge)
![VoxelMorph](https://img.shields.io/badge/VoxelMorph-512DA8?style=for-the-badge)

</p>

### Generative AI & LLM Engineering

<p align="center">

![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![RAG](https://img.shields.io/badge/Retrieval_Augmented_Generation-673AB7?style=for-the-badge)

</p>

### Backend, Databases & Data Engineering

<p align="center">

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
</p>

### Cloud, DevOps & MLOps

<p align="center">

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</p>

### Data Science & Visualization

<p align="center">

![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

</p>

---

## 📊 GitHub Analytics

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=stackSentinel-32&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true&rank_icon=github" />

<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=stackSentinel-32&layout=compact&theme=github_dark&hide_border=true&langs_count=8" />

<br />

<img width="70%" src="https://streak-stats.demolab.com?user=stackSentinel-32&theme=github-dark-blue&hide_border=true" />

<br />

<img width="98%" src="https://github-readme-activity-graph.vercel.app/graph?username=stackSentinel-32&theme=github-compact&hide_border=true&area=true" />

</div>

---

## 🌱 Beyond the Code

I believe the universe is a single equation — every living and non-living thing is a variable, and no change is ever truly local.

That curiosity is what draws me toward mathematics, biology, intelligent systems, and the connections between them.

<div align="center">

### "The equation of attachment has invisible variables."

<br />

**Always learning. Always experimenting. Always building.**

<br />

[![Let's Connect](https://img.shields.io/badge/Let's_Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/piyush-madheshiya-62aa78340/)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1d4ed8,100:0d1117&height=120&section=footer"/>

</div>

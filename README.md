<div align="center">

# `> Devashish Rawat`

### Data Scientist · ML Engineer · Builder of Things That Actually Work

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1000&color=00F7FF&center=true&vCenter=true&width=600&lines=Turning+raw+data+into+real+decisions.;Machine+Learning+%7C+Deep+Learning+%7C+Computer+Vision;Multi-Agent+Systems+%7C+LLM+Pipelines+%7C+GenAI;Building+end-to-end+ML+systems+since+day+one.)](https://git.io/typing-svg)

</div>

---

## `whoami`

```python
devashish = {
    "role"      : "Data Scientist / ML Engineer",
    "focus"     : ["AI Agents & LLM Pipelines", "Forecasting & Optimization",
                   "Computer Vision", "Anomaly Detection"],
    "currently" : "Building multi-agent systems & production-ready ML pipelines",
    "shipped"   : ["Multi-agent planner", "5 deployed ML apps", "Chrome Extension", "NILM energy disaggregation study"],
    "fun_fact"  : "My planner has a Matrix rain terminal UI — because why not",
}
```

---

## `⚡ Featured Projects`

<table>
<tr>
<td colspan="2" valign="top">

### 🕐 [Chrono](https://github.com/Devashish-Rawat1/chrono) &nbsp;·&nbsp; [**▶ Live Demo**](https://chrono-60aj.onrender.com/)

**Autonomous Multi-Agent Weekly Planner — Matrix-Themed Terminal UI**

A multi-agent planning assistant that turns a short conversation into a fully-scheduled week, then ships three outputs: **Google Calendar events**, a **styled Excel planner**, and a **plain-English summary**. Core design principle — *the LLM judges, but Python schedules*: Groq classifies task focus & urgency, while a deterministic constraint solver handles every minute of placement (no double-booking, breaks respected, honest capacity reporting).

- **Multi-agent pipeline**: onboarding → task analysis (LLM) → deterministic scheduler → 3 outputs
- **One codebase, two modes**: Eel desktop app + FastAPI hosted web app (frontend auto-detects)
- Google Calendar OAuth 2.0 (redirect flow + PKCE), per-user sessions, live on Render
- Retro terminal UX: Matrix rain, animated ASCII face, voice clips, block cursor

`Python` `FastAPI` `Groq LLM` `Agno` `Multi-Agent` `Google Calendar API` `OAuth2` `openpyxl` `Eel` `Render`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📦 [DemandSense](https://github.com/Devashish-Rawat1/DemandSense)

**ML-Powered Demand Forecasting & Inventory Optimization**

End-to-end retail intelligence system — from raw sales data to actionable inventory decisions. Trained 4 models on 913K rows of retail history, deployed as an interactive dashboard.

- Best model: **XGBoost** (RMSE 7.91 / MAPE 12.44%)
- SHAP explainability for business-ready insights
- EOQ, Safety Stock & Reorder Point planner
- Batch prediction via CSV upload
- Live on [Streamlit Cloud](https://e-commerce-demand-forecasting-mjlqjwbeigqfx8abcq8mua.streamlit.app/)

`XGBoost` `LightGBM` `LSTM` `SHAP` `Streamlit` `Plotly` `Pandas`

</td>
<td width="50%" valign="top">

### 🎨 [StyleFusion-HF](https://github.com/Devashish-Rawat1/StyleFusion-HF)

**Real-Time Neural Style Transfer via AdaIN**

Implemented the Huang & Belongie (2017) AdaIN architecture from scratch. VGG-19 encoder extracts features; a custom decoder reconstructs stylized images. Two-phase training curriculum on Kaggle.

- Arbitrary content + style image pairs
- Alpha slider to control stylization intensity
- Real-time inference via Gradio
- Deployed on [Hugging Face Spaces](https://huggingface.co/spaces/Drazan/StyleFusion-HF)

`PyTorch` `VGG-19` `AdaIN` `Gradio` `Hugging Face` `Computer Vision`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⭐ [Path-To-Anime](https://github.com/Devashish-Rawat1/Path-To-Anime-v1.2)

**Chrome Extension — Anime Discovery Companion**

A full-featured Chrome Extension (Manifest V3) for anime discovery. Smart filters by genre, rating, episode count; streaming platform links; personalized recommendations; and a personal watchlist.

- Smart multi-filter search engine
- Direct links to Netflix, Crunchyroll, HiDive
- Published on [Chrome Web Store](https://chromewebstore.google.com/detail/path-to-anime/hmkdpjckcgcmhbdpiimkaddjhhfcgbpg)
- My Anime List with shareable watchlists

`JavaScript` `HTML` `CSS` `Chrome Extension` `Manifest V3`

</td>
<td width="50%" valign="top">

### 🚗 [CarScope-AI](https://github.com/Devashish-Rawat1/CarScope-AI)

**Anomaly Detection for Used Car Fraud Analysis**

End-to-end machine learning pipeline and Streamlit app for used car price prediction, anomaly detection, and fraud analysis in the Indian automotive market.

- Multi-Model Consensus system flags high-confidence fraud using a majority-voting
- XGBoost-based fair market price estimation
- Isolation Forest, Local Outlier Factor and DBSCAN for anomaly detection
- Interactive 3D PCA visualization of anomaly clusters
- Live on [Streamlit Cloud](https://carscope-ai-hmrqvpiry8ewehhz3kvevw.streamlit.app/)

`XGBoost` `Scikit-Learn` `Isolation Forest` `LOF` `PCA` `Anomaly Detection`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧺 [REFIT Disaggregation](https://github.com/Devashish-Rawat1/REFIT_Disaggregation_Assignment)

**NILM — Appliance Power from Whole-House Data Alone**

End-to-end smart-home energy pipeline — cleaned the raw REFIT dataset, studied usage across 6 households, and trained 5 models to estimate washing-machine power from the aggregate signal alone.

- Best model: **Random Forest** (RMSE 93.91 W)
- Chronological split, zero data leakage (verified)
- Failure analysis + utility-facing recommendations
- Interactive [Streamlit report](https://github.com/Devashish-Rawat1/REFIT_Disaggregation_Assignment)

`Scikit-Learn` `XGBoost` `LightGBM` `PyTorch` `Streamlit` `NILM`

</td>
<td width="50%" valign="top">

### `// more in the works...`

<pre>
$ git log --oneline -1
✔ shipped: REFIT Disaggregation [NILM]  — washing-machine load monitoring study

$ git status
On branch main
Changes staged for commit:
  - new_project_1.py  [RAG pipeline]
  - new_project_2.py  [LLM powered application]
  - new_project_3.py  [Generative AI]
  - new_project_4.py  [MLOps tooling]

Stay tuned. 👀
</pre>

</td>
</tr>
</table>

---

## `🛠 Tech Stack`

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**GenAI & AI Agents**

![AI Agents](https://img.shields.io/badge/AI%20Agents-Multi--Agent%20Systems-8A2BE2?style=for-the-badge&logo=probot&logoColor=white)
![Agno](https://img.shields.io/badge/Agno-Agent%20Framework-FF5A5F?style=for-the-badge&logo=fastapi&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-LLM%20Inference-F55036?style=for-the-badge&logo=lightning&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-LLM%20Routing-6566F1?style=for-the-badge&logo=openai&logoColor=white)
![LLMs](https://img.shields.io/badge/LLMs-Llama%203.3%2070B-0467DF?style=for-the-badge&logo=meta&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-Retrieval%20Augmented-00A86B?style=for-the-badge&logo=databricks&logoColor=white)

**ML / Deep Learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189AB4?style=for-the-badge&logo=xgboost&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02B875?style=for-the-badge&logo=leaf&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

**Data & Visualization**

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=seaborn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-FF6B6B?style=for-the-badge&logo=data&logoColor=white)

**Deployment & Tools**

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?style=for-the-badge&logo=gradio&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)
![Anaconda](https://img.shields.io/badge/Anaconda-44A833?style=for-the-badge&logo=anaconda&logoColor=white)

---

## `GitHub Stats`

<div align="center">

<img height="160" src="https://github-readme-stats.vercel.app/api?username=Devashish-Rawat1&show_icons=true&theme=radical&hide_border=true&count_private=true" />
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Devashish-Rawat1&layout=compact&theme=radical&hide_border=true" />

</div>

<div align="center">

[![GitHub Streak](https://streak-stats.demolab.com?user=Devashish-Rawat1&theme=radical&hide_border=true)](https://git.io/streak-stats)

</div>

---

## `Connect`

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Devashish%20Rawat-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/devashish-rawat-59786a284)
[![Instagram](https://img.shields.io/badge/Instagram-devashish__rawat-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/devashish__rawat)
[![Hugging Face](https://img.shields.io/badge/HuggingFace-Drazan-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/spaces/Drazan)
[![Chrome Store](https://img.shields.io/badge/Chrome%20Extension-Path--to--Anime-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/path-to-anime/hmkdpjckcgcmhbdpiimkaddjhhfcgbpg)

</div>

---

<div align="center">

*"The model is only as good as the engineer behind it."*

</div>

<div align="center">
  <img src="vibing.gif" alt="vibing" width="500" />
</div>
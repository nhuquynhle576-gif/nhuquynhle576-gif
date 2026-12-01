<h1 align="center">Hi, I'm Lê Như Quỳnh 👋</h1>
<h3 align="center">Business Analyst · Business Data Analyst</h3>

<p align="center">
  I turn business needs into clear requirements, and data into insights that support decisions.
</p>

<p align="center">
  <a href="https://nhuquynhle576-gif.github.io"><img src="https://img.shields.io/badge/Portfolio-0A66C2?style=flat&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="mailto:nhuquynhle576@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://voidono.itch.io/hanu"><img src="https://img.shields.io/badge/My%20game-FA5C5C?style=flat&logo=itchdotio&logoColor=white" alt="itch.io"></a>
  <img src="https://img.shields.io/badge/Hanoi%2C%20Vietnam-555555?style=flat&logo=googlemaps&logoColor=white" alt="Location">
</p>

---

### About me

- 🎓 Fourth-year **Information Technology** student at **Hanoi University (HANU)**, GPA 3.2/4 · 2× merit-based scholarship
- 💼 **Business Analyst Collaborator at Alphaway** (since 08/2026) on **MB Bank** projects: campaign mini-games, mini-apps and internal analytics tools · previously BA Intern on a **BIDV** payment hub
- 📊 **Data side**: forecasting, NLP classification and risk-ranking projects in Python — with careful evaluation and no data leakage
- 🌱 Currently exploring **LLM multi-agent systems that generate test cases from requirement specs**
- 🗣️ English B2 (HANU certificate)

### What I do

| Business Analysis | Data Analysis |
|---|---|
| Requirement gathering with PO & stakeholders | SQL, Excel, Power BI dashboards |
| BRD / SRS / FS, user stories & acceptance criteria | Python: pandas, NumPy, scikit-learn, XGBoost |
| Use case, activity, sequence diagrams, BPMN | Time-series forecasting (ARIMA, SARIMAX) |
| Wireframes & interaction flows in Figma | NLP models (TF-IDF, PhoBERT, XLM-R) |
| Agile / Scrum with Jira & Confluence | Model evaluation, SHAP, error analysis |

### Tools

![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white)
![Confluence](https://img.shields.io/badge/Confluence-172B4D?style=flat&logo=confluence&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white)
![draw.io](https://img.shields.io/badge/draw.io-F08705?style=flat&logo=diagramsdotnet&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

### Business Analysis work

| Project | What I did |
|---|---|
| **MB 32 Birthday Mini Game** · MB Bank | SRS for a customer-appreciation mini-app: tickets based on customer tenure, 3 transaction missions to unlock rewards, 3-tier reward split, CMS and data integration — refined across 9+ versions with PO, Dev and QC. |
| **Money Hunter Mini Game** · MB Bank | SRS for a transaction-streak campaign game: mission rules, leaderboard, key/reward mechanics, error screens and CMS — aligned with the final Figma design. |
| **Micro-Analysis Tool & Regional Overview (CIB / SME)** · MB Bank | Business analysis for an internal tool that shows branch market share and targets; multi-level approval workflow, change requests and region → branch reports. |
| **Payment Hub – Phase 2 (DRO)** · BIDV, *BA Intern 2025* | Gathered requirements with the PO, wrote SRS & FS, user stories with acceptance criteria, 10+ Figma screens; worked in Scrum. |
| **The Horizons – Travel Booking Platform** · ISD course, *Lead BA* | Real client (Viet Herping). Ran 3 Scrum sprints: backlog of 31 user stories, full SRD, 20+ wireframes, use case / activity / sequence diagrams, change & decision log approved by the client, and test cases with RTM and defect logs. |
| **Kính Tâm** · E-Business course, *Team Leader* | Pre-launched an online store for ritual preparation: competitor analysis, customer interviews, 11 usability tests (87.5% task completion), A/B/C content tests. |
| **[FIT: The Time Stone](https://voidono.itch.io/hanu)** · game | Game idea, storyline and functional design for a pixel-art RPG (Godot), playable on web & mobile. ★ 5.0 on itch.io. |

### Data & ML projects

#### 🌸 [Short-term Flower Demand Forecasting](https://github.com/nhuquynhle576-gif/BDM_finalProject_2026) — *Big Data Mining*
Can Google Trends predict event-driven flower demand? Collected data from 5 sources (YouTube, Google Trends, Instagram, TikTok, Facebook), built a rolling-origin evaluation with **1,260 out-of-sample forecasts**, compared ARIMA, SARIMAX, Linear Regression and a hybrid-hurdle model (XGBoost + SARIMAX). **SARIMAX cut MAE by 10.17% vs ARIMA**; SHAP showed search interest is a key driver.
`Python` `pandas` `SARIMAX` `XGBoost` `SHAP`

#### 💬 [ViGoEmotions — Is One Threshold Enough?](https://github.com/nhuquynhle576-gif/ViGoEmotions-threshold-calibration) — *Advanced Topics in IT*
Classified 20,664 Vietnamese social-media comments into 28 emotion labels. Compared TF-IDF + LR, BiLSTM, PhoBERT and ViSoBERT; an **ensemble reached Macro-F1 0.643**. **My part:** PhoBERT training over 3 seeds and threshold calibration (fixed / global / per-label) with cross-fitting and paired bootstrap — showing most validation gains from per-label thresholds do not carry to test.
`PyTorch` `PhoBERT` `NLP` `Multi-label`

#### 🔎 [Second Pair of Eyes](https://github.com/XuanVu05/Translation-Quality-Estimation) — *Machine Learning Applications*
A reference-free system that ranks machine translations by risk of critical errors so reviewers check the riskiest first. 9,926 EN–DE pairs (WMT20 MQM), document-level split to avoid leakage. **Logistic Regression: AP 0.197 vs 0.139 for rules**; XLM-R found 40% of critical errors in the top 20% reviewed. Bootstrap confidence intervals for every comparison.
`scikit-learn` `XLM-R` `Ranking` `Evaluation`

### Activities & awards

- 🏅 Merit-based academic scholarship, HANU — twice (Semester 2, 2024–2025 and 2025–2026)
- 🎉 Executive Committee, Youth Union & Student Association, Faculty of IT (HANU) — Events team; organised seminars and events for 500+ students
- 💚 Head of Finance, “Lá trao gửi yêu thương” charity club — Phan Đình Phùng High School, Hà Tĩnh (grades 11–12)

---

<p align="center"><i>Open to Business Analyst / Business Data Analyst opportunities.</i></p>

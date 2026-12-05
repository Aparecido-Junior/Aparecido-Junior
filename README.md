# 👋🏿 Hi, I'm Aparecido 👨🏿‍💻

**Data Analyst in training · Master's in Business Analytics, Kaplan Business School, Sydney**

I turn raw, messy data into answers people can act on. I clean it, model it, automate it and explain it. Below are three projects that show the full range, from SQL analysis through machine learning to a production-style data pipeline.

📍 Sydney, Australia · 📫 [aparecido.jfilho@outlook.com](mailto:aparecido.jfilho@outlook.com) · 💼 [LinkedIn](https://www.linkedin.com/in/aparecido-jose-dias-junior-1aa906343)

---

## 📂 Portfolio

| | Project | What it shows | Stack |
|---|---|---|---|
| 📈 | [Daily Brazilian Stock Report](#-1-daily-brazilian-stock-report--automated-data-pipeline) | Data engineering · automation · APIs | Python · PostgreSQL · FastAPI · GitHub Actions |
| 🏠 | [Sydney Property Investment Analytics](#-2-sydney-property-investment-analytics--machine-learning) | Machine learning · ETL · business insight | Python · scikit-learn · XGBoost |
| 💼 | [Data Analyst Job Market Analysis](#-3-data-analyst-job-market-analysis--sql) | SQL analysis · joins · CTEs | PostgreSQL · SQL |

---

### 📈 1. Daily Brazilian Stock Report — Automated Data Pipeline

**The problem:** tracking how Brazil's biggest stocks perform against the market means pulling, storing and analysing new data every single day.

**What I built:** an end-to-end pipeline that runs itself every weekday after the B3 close. It follows the classic six stages of a data pipeline:

`Yahoo Finance` → `ingestion & cleaning` → `PostgreSQL warehouse (Supabase)` → `FastAPI layer` → `SQL analytics` → `auto-updated charts`

- Tracks 8 blue-chip B3 stocks (Petrobras, Vale, Itaú, Bradesco, Ambev, B3, WEG, Magazine Luiza) against the **Ibovespa** benchmark
- **Idempotent upserts** — safe to re-run without creating duplicate rows
- **REST API** in front of the database, so the notebook and charts never touch the database directly
- SQL **window functions** for returns, moving averages and volatility
- **Scheduled on GitHub Actions**, with automated tests on every change

| Cumulative return vs Ibovespa | Performance leaderboard |
|---|---|
| ![Cumulative returns](assets/stocks_cumulative_returns.png) | ![Leaderboard](assets/stocks_leaderboard.png) |

🔒 *Private repository — code walkthrough available on request.*

---

### 🏠 2. Sydney Property Investment Analytics — Machine Learning

**The problem:** Sydney is one of the world's most expensive housing markets, and the city-wide average hides huge differences between suburbs. How should an investor decide where the value is?

**What I built:** a capstone project analysing **2.2 million NSW Government property sales**. It cleans the raw records into Sydney residential sales from 2021–2025, joins two official datasets, groups 33 local government areas into 10 regions, and trains models to predict sale prices.

- **Random Forest: R² = 0.80** (MAE $285K), beating XGBoost (R² = 0.70)
- Out-of-bag score of 0.796 vs a test score of 0.799, so the model generalises rather than memorising the training data
- **Property size and region** drive about 75% of the predictions
- Premium regions carry more **price volatility**; Western Sydney is cheaper and more stable

| Average price by region | Predicted vs actual price |
|---|---|
| ![Price by region](assets/property_region_price.png) | ![Predicted vs actual](assets/property_pred_actual.png) |

🔒 *Private repository — notebook available on request.*

---

### 💼 3. Data Analyst Job Market Analysis — SQL

**The question:** which data analyst skills pay the most, and which are in the highest demand?

**What I did:** wrote five PostgreSQL queries against a database of 2023 job postings, using **joins, CTEs, aggregations and filtering** to find:
1. the top-paying remote data analyst roles
2. the skills those top roles require
3. the most in-demand skills
4. the skills linked to the highest salaries
5. the "optimal" skills, which are both high-demand and high-paying

**Key finding:** **SQL is the most demanded skill (92,628 postings)**, ahead of Excel and Python, which makes it the best first skill to learn.

| Top-paying remote roles | Most in-demand skills |
|---|---|
| ![Top paying jobs](assets/sql_top_paying_jobs.png) | ![In-demand skills](assets/sql_in_demand_skills.png) |

👉 **[View the project](https://github.com/Aparecido-Junior/sql_project_data_job_analysis)**

---

## 🛠️ Tech Stack

**Languages & data**
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)

**Machine learning & visualisation**
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=Tableau&logoColor=white)

**Data engineering & tools**
![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)
![Google Colab](https://img.shields.io/badge/Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)

---

## 🌐 Connect with Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aparecido-jose-dias-junior-1aa906343)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@aparecidojdj)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aparecido.jfilho@outlook.com)
[![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?style=for-the-badge&logo=Instagram&logoColor=white)](https://instagram.com/its_cido)
[![Pinterest](https://img.shields.io/badge/Pinterest-%23E60023.svg?style=for-the-badge&logo=Pinterest&logoColor=white)](https://pin.it/hXM3BF38a)

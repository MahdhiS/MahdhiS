<p align="center">
  <img src="assets/banner.jpg" alt="Pixel art of a person coding beside Kandy Lake at night, with the words: Hello world, I'm Mahdhi!" width="100%"/>
</p>
 
<p align="center">
  <b>Mahdhi Shafraz</b><br/>
  Data Science / Data Engineering<br/>
  Open to internships
</p>
 
<p align="center">
  <a href="https://www.linkedin.com/in/mahdhi-shafraz/"><img src="assets/linkedin.svg" alt="LinkedIn" width="40"/></a>
  &nbsp;
  <a href="mailto:mahdhi.dev@gmail.com"><img src="assets/email.svg" alt="Email" width="40"/></a>
</p>
 
I'm a third-year Data Science undergraduate at SLIIT, Sri Lanka. I take messy, real data and turn it into decisions people can use.
 
- **2nd place out of 100+ teams**, SLIIT CodeFest Datathon 2026 (national competition)
- **Best Presenter Award**, DTecBiz 2026 Research Symposium
- **CGPA 3.98 / 4.00**, Dean's List in all 4 semesters
 
## Projects
 
### [Shelfcast](https://github.com/MahdhiS/shelfcast)
 
**How much should a supermarket order for the next two weeks?** Shelfcast answers this for every item in 54 stores, using 125 million rows of real sales.
 
**Result: 20.3% fewer unsold units** than ordering from a simple 4-week average, on two weeks of sales the models never saw.
 
<a href="https://github.com/MahdhiS/shelfcast"><img src="assets/shelfcast_architecture.png" alt="Shelfcast architecture: data sources, PostgreSQL and dbt warehouse, Databricks features, LightGBM models, FastAPI app and Power BI report" width="100%"/></a>
 
- **Pipeline:** Python and PostgreSQL, with a dbt warehouse of 18 models and 49 data tests. The same warehouse also runs on Databricks.
- **Models:** forecast error (WAPE) went from 61.0% with a 4-week average, to 57.6% with Ridge, to 53.3% with LightGBM in cross-validation.
- **App:** FastAPI in Docker, with 29 automated tests on every push.
 
`Python` `SQL` `PostgreSQL` `dbt` `Databricks` `PySpark` `LightGBM` `SHAP` `MLflow` `FastAPI` `Docker` `Power BI`
 
### [KitchenRadar](https://github.com/MahdhiS/kitchen-radar) · in progress
 
**If a city can't inspect every restaurant, which ones should it visit first?** New York inspected 71% of its restaurants in fiscal year 2026, and the target was 100%. KitchenRadar will rank them by risk every week, using live city data.
 
<a href="https://github.com/MahdhiS/kitchen-radar"><img src="assets/kitchen_radar_architecture.png" alt="KitchenRadar planned architecture: two APIs, Python, Cloud Storage, BigQuery and dbt, scikit-learn and MLflow, Looker Studio, orchestrated by Airflow" width="100%"/></a>
 
- **Done:** data dictionaries for both data sources.
- **Now:** profiling 296,005 rows of inspection data, covering 31,519 restaurants, to find problems before they reach the pipeline.
- **Next:** a weekly Airflow pipeline into BigQuery with dbt, then a model that must beat the simple rule of visiting the worst previous scores first.
 
`Python` `pandas` `REST APIs` · planned: `Airflow` `BigQuery` `dbt` `scikit-learn` `MLflow`
 
### [Hotel Cancellation Risk](https://github.com/MahdhiS/hotel-cancellation)
 
**Which hotel bookings should pay a deposit?** I led a team of 4 and built the customer segments and the deposit rule.
 
**Result: the rule catches 66% of cancellations** on test data. [Watch the 5-minute demo](https://youtu.be/-P9RIEfNi5k)
 
`Python` `scikit-learn` `XGBoost` `K-Means`
 
## Tools
 
<p><img src="assets/tech_stack.png" alt="Tech stack logos. The same tools are listed as text below." width="100%"/></p>
 
<details>
<summary>Tools as text</summary>
 
- **Languages and databases:** Python, SQL, R, PostgreSQL, SQL Server, MySQL
- **Pipelines and DevOps:** dbt, Databricks, PySpark, Docker, GitHub Actions, Git
- **Machine learning:** scikit-learn, LightGBM, Optuna, SHAP, MLflow
- **Analytics and BI:** pandas, NumPy, Matplotlib, Seaborn, Jupyter, Power BI
- **AI apps and APIs:** LangChain, ChromaDB, Gemini API, Claude, FastAPI, Retrieval-Augmented Generation (RAG)
- **Up next in KitchenRadar:** Airflow, BigQuery, Google Cloud Storage, Data Studio
 
</details>
 
**Certifications:** Supervised Machine Learning (DeepLearning.AI and Stanford Online) · Data Analysis with Python (IBM) · Python for Data Science & AI (IBM)
 
---
 
Away from the keyboard, I play chess and host events as a compere.
 

---
layout: demo
title: CV
hide_title: true
permalink: /about/
icon: pencil-square
type: page
---

## Sergio Córdoba

**Applied Data Scientist · ML/AI Engineering · Business-Oriented · Forward-Deployed Engineering · Product Ownership**

Zaragoza, Spain · [linkedin.com/in/sergiocordoba](https://www.linkedin.com/in/sergiocordoba)

## Summary
{: style="font-size: 20px;"}

Senior data scientist and ML engineer with a background in mathematics and physics and 10 years taking machine learning and AI from business problem to production, mainly in a high-scale airline. I frame the use case with stakeholders, choose a simple and maintainable approach, deploy it and track it with business KPIs.

## Languages
{: style="font-size: 20px;"}

Spanish (native), English (professional), French (basic)

## Skills
{: style="font-size: 20px;"}

{% assign skills = "Python:3, SQL:3, R:2, PySpark:2, scikit-learn:2, XGBoost:3, LightGBM:1, classification:2, regression:2, clustering:2, time series:1, optimization:2, A/B testing:2, price elasticity:1, RAG:3, LLMs:3, agentic AI:2, embeddings:2, Azure OpenAI:2, AWS:3, SageMaker:2, Lambda:1, Redshift:2, S3:1, EMR:1, Azure:2, AI Search:1, Blob Storage:1, GCP:1, BigQuery:1, Cloud Functions:1, Google Analytics (GA4):1, Docker:2, Airflow:3, MLflow:2, ONNX:1, FastAPI:2, REST APIs:1, Git:1, pytest:1, Grafana:1, Datadog:1, use case definition:2, stakeholder management:3, business KPIs:3, mentoring:1, code review:1, Scrum:1" | split: ", " %}

<p style="line-height: 1.9;">
{% for item in skills %}{% assign s = item | split: ":" %}{% case s[1] %}{% when "3" %}{% assign look = "font-size: 17pt; color: #000;" %}{% when "2" %}{% assign look = "font-size: 13pt; color: #444;" %}{% else %}{% assign look = "font-size: 10.5pt; color: #707070;" %}{% endcase %}<span style="white-space: nowrap; margin-right: 10px; {{ look }}">{{ s[0] }}</span> {% endfor %}
</p>

## Education
{: style="font-size: 20px;"}

- Postgraduate Diploma in Advanced Methods in Applied Statistics, UNED (2017)
- MSc in Mathematical Modelling and Research, Statistics and Computing, University of Zaragoza (2015). Thesis: TEM micrograph modelling
- Postgraduate Diploma in Microsystems and Smart Instrumentation, University of Zaragoza (2013). Thesis: Geiger counter calibration
- MSc in Physics (5-year degree), University of Zaragoza (2013)

<hr style="border: 0; border-top: 2px solid #999;">

## Experience

### AI Consultant (Freelance), Hibrids

*Mexico City, Mexico (Remote) · Apr 2026 – Jul 2026*

- Agentic AI pilot for a consumer goods multinational, with a distributed team in Spain and Latin America, tested live by business users (Python, OpenAI, FastAPI, Streamlit, Docker, Railway). Migrated a second client's pilot to Railway.

### Senior Data Scientist, Vueling Airlines (via KnowMadMood)

*Zaragoza, Spain · 2018 – 2025*

Data products for sales, customer and digital areas, from business goals to production and reporting to directors.

- **Real-time bag pricing:** purchase-probability model (XGBoost) plus price optimization, the first model deployed in the airline's pricing platform (Navitaire, ONNX); it priced close to half of website bookings in real time for one year. A randomized 3-way live test set the pricing method route by route.
- **Product recommender:** took over a pilot built by Amazon and moved it to the in-house Airflow architecture. Real-time recommendations in the production mobile app (SageMaker, Lambda, API Gateway) and a daily email batch.
- **Flight-operations RAG (Azure AI Search, OpenAI):** built the ingestion of about 7,000 pages of manuals (API and SharePoint sources, PDF and XML extraction, chunking, embeddings), opened to business users in pre-production. Contributed to its validation with DeepEval.
- **Personalization tech lead (2023 – 2024):** first initiatives of a proposed personalization department (Customer 360, segmentation, lifetime value, propensity). Mentored one team member; results reported to senior management.
- **Customer 360 and lifetime value:** redesigned the reference customer datamart for millions of customers (PySpark, Redshift, Airflow); its churn and value models became the business benchmark for marketing campaigns.
- **Pipelines and MLOps:** moved forecasting and pricing workflows from R and Hadoop to Redshift and Python, cutting ETL run times from hours to minutes. MLflow, project templates, code review and drift monitoring.

### PhD Candidate (part-time), Intelligent Systems Program, UNED

*Madrid, Spain · 2018 – 2021*

Research on word embeddings and their compositionality (Python, gensim, word2vec, BERT). Not completed.

### Data Scientist, NTT Data (formerly everis)

*Zaragoza, Spain · 2016 – 2018*

Search engines in production for a government client and a bank (Java, Elasticsearch); graph databases.

### BI Consultant, Banco Sabadell (via Innova TSN)

*Barcelona, Spain · Aug 2016 – Nov 2016*

Customer revenue estimation, marketing campaign KPIs and process automation (R, SAS, SQL).

### Graduate Research Fellow, Nanoscience Institute of Aragon (INA), University of Zaragoza

*Zaragoza, Spain · 2015 – 2016*

Tool to model electron micrographs (R, C/C++, Gaussian mixture models); talk at NANOMATH 2016 (Toulouse).

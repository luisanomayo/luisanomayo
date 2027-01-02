<div align="center">

<img src="https://avatars.githubusercontent.com/u/36841345?v=4" width="150" height="150" alt="Ame Avan-Nomayo" />

# Ame Avan-Nomayo

**Data & Analytics Professional**

I work in marketing analytics and business intelligence, and I also build the data systems behind that work.

[LinkedIn](https://www.linkedin.com/in/ame-avan-nomayo/) · [Email](mailto:luisanomayo@gmail.com) · [GitHub](https://github.com/luisanomayo)

</div>

At Nethermind, I owned marketing data from source to dashboard. I brought website, social media and product data into automated reporting, saving about 12 hours of manual work a month, and built AI-assisted tools for lead classification, product sentiment analysis and brand monitoring.

Exposure to the broader data lifecycle through this work led to a deeper focus on data engineering, developing capabilities in ETL/ELT pipeline development, workflow orchestration, streaming data and analytical warehousing.

## How I work with data

<img src="assets/lifecycle.svg" width="100%" alt="Collect, prepare, analyse, communicate" />

## My path

<img src="assets/path.svg" width="100%" alt="Finance and accounting, then MSc Data Science, then analytics at Nethermind, then data engineering" />

## Engineering projects

### DataTel — incremental ELT and analytical warehousing

<img src="assets/datatel.svg" width="100%" alt="DataTel pipeline: three source systems flow through incremental ELT into a BigQuery warehouse." />

**1M+ records** across three operational systems.

Consolidates customer, billing and network-session data into a BigQuery warehouse for revenue and usage analysis.

- Incremental loading and watermark management
- Freshness, completeness and integrity checks
- Quarantine handling and analytical aggregates
- Airflow orchestration and BigQuery loading

`Python` `SQL` `Airflow` `Docker` `GCP`

[Explore DataTel](https://github.com/luisanomayo/datatel-incremental-elt-pipeline)

### QuickCart — transaction and revenue reconciliation

<img src="assets/quickcart.svg" width="100%" alt="QuickCart reconciliation flow across orders, payments and bank settlements." />

**150K+ records** across orders, payments and bank settlements.

Cleans transaction logs and reconciles internal payment records against bank settlements to identify exceptions and establish a defensible revenue view.

- Nested JSONL parsing and standardisation
- Payment-attempt ranking and deduplication
- Settlement matching and orphan identification
- SQL-based reconciliation outputs

`Python` `SQL` `PostgreSQL` `CTEs` `Window functions`

[Explore QuickCart](https://github.com/luisanomayo/quickcart-payment-reconciliation)

### WikiPulse — real-time streaming pipeline

<img src="assets/wikipulse.svg" width="100%" alt="Wikimedia events flow through Google Pub/Sub, validation and cleaning into MongoDB Atlas" />

Tracks Wikipedia editing activity as it happens, with minute-level views of top pages, user activity and bot versus human edits.

- Ingestion separated from processing
- Rejected events kept, with the reason
- Raw events retained for audit and replay

`Python` `Google Pub/Sub` `MongoDB Atlas`

[Explore WikiPulse](https://github.com/luisanomayo/wikipulse-streaming-pipeline)

## Toolkit

| Area | Capabilities and tools |
|---|---|
| Analytics & BI | Performance analysis, KPI development, reporting, Looker Studio, Tableau, Plotly |
| Data integration | APIs, Python, SQL, Pandas, ETL/ELT |
| Data quality & modelling | Validation, reconciliation, transformation, analytical data models |
| Orchestration & platforms | Airflow, Docker, GCP, Pub/Sub, BigQuery, PostgreSQL, MongoDB Atlas |
| Applied AI & NLP | LLM APIs, scikit-learn, sentiment analysis, topic modelling |

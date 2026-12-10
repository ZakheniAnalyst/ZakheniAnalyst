## Hi there, I'm Zakheni 👋

**Data Engineer | Analytics & BI**

I build reliable data pipelines and turn raw data into insights businesses can act on. My work covers ingestion, transformation, data quality, dimensional modelling and dashboards, on both Snowflake and Databricks and the modern data stack.

### 🛠️ Core Skills
- **Data Engineering:** SQL, Snowflake, dbt PySpark, Databricks, Python
- **Cloud & Platforms:** Azure, AWS, Unity Catalog, Delta Lake
- **Analytics & BI:** Star schema modelling, Power BI, DAX, AI/BI dashboards

### 🚀 Featured Engineering Projects

#### 📦 Olist E-Commerce Analytics Engineering Pipeline: AWS S3 → Snowflake → dbt → Power BI
*End-to-end ELT pipeline with least-privilege governance, tested dimensional models and executive BI*
- **Architecture:** Raw Olist CSV files land in Amazon S3, ingest into Snowflake's `RAW` schema via a read-only storage integration and external stage, transform through `STAGING` views and a dimensional `MARTS` star schema in dbt Core, and feed a two-page Power BI report.
- **Stack:** AWS S3, Snowflake, dbt Core, Power BI, SQL, GitHub
- **Highlights:** Processed ~1.4M rows across 9 relational tables using path-scoped IAM roles and key-pair authentication. Built automated dbt data quality tests and surfaced 13.49M net revenue across 98K orders, late delivery trends (6.77%), and delivery impact on customer review scores (4.09 avg) across *Sales Overview* and *Delivery & Satisfaction* dashboards.
- 🔗 Repo: https://github.com/ZakheniAnalyst/olist-s3-snowflake-dbt

#### 🛍️ E-Commerce API ELT Pipeline: DummyJSON → AWS S3 → Snowflake → dbt → Tableau

*End-to-end API-driven ELT pipeline with automated orchestration and interactive BI reporting*

- **Architecture:** Python ingests paginated product, user and cart data from the DummyJSON REST API and lands raw JSON in Amazon S3. Snowflake loads the data into a `RAW` schema using a secure storage integration, while dbt transforms nested JSON into staging views and analytical marts. Tableau Public visualizes the resulting data.
- **Stack:** Python, REST API, AWS S3, AWS IAM, Snowflake, dbt (dbt-snowflake), SQL, GitHub Actions, Tableau Public
- **Highlights:** Implemented key-pair authentication, least-privilege IAM access, idempotent data loading and automated GitHub Actions orchestration. Built flattened staging models and dimensional marts, including `fct_cart_items` (788 rows) and `dim_users` (208 rows). The Tableau dashboard covers revenue, product performance, customer demographics and geographic trends.
- 🔗 Repo: [dummyjson-data-pipeline](https://github.com/ZakheniAnalyst/dummyjson-data-pipeline)

#### 💳 Finance Fraud & Loans: Lakeflow Declarative Pipeline
*Medallion pipeline with data quality quarantine and fraud risk scoring*
- **Architecture:** Auto Loader ingests 11 CSV files into Bronze streaming tables, cleaned in Silver, modelled as a star schema in Gold, then surfaced in an AI/BI dashboard. Records that fail hard data quality rules are routed to a Quarantine table with failure reasons.
- **Stack:** Databricks Free Edition, Lakeflow Declarative Pipelines, Auto Loader, Unity Catalog, Serverless Compute, PySpark, SQL
- **Highlights:** Processed about 50k transactions with roughly 7% injected errors. Handled mixed date formats, country typos and duplicates, applied data quality expectations, and built risk rules with an anomaly score plus daily activity, branch risk and loan portfolio aggregates.
- 🔗 Repo: https://github.com/ZakheniAnalyst/Spark-Declarative-Pipeline-Finance-Fraud-Loans-

#### 🛒 E-Commerce ELT Pipeline: AWS S3 → Snowflake → dbt → Power BI
*Cloud-native ELT with tested, dimensional models*
- **Architecture:** Parquet files land in AWS S3, load into a Snowflake RAW schema, and are transformed with dbt through Staging, Intermediate and Marts layers, then consumed in Power BI.
- **Stack:** AWS S3, Snowflake, dbt, Power BI, Python, GitHub
- **Highlights:** Row count validation and referential integrity checks on load, dbt data quality tests, and a star schema (`dim_customers`, `dim_products`, `fct_orders`, `fct_order_items`) built from 5 related tables.
- 🔗 Repo: https://github.com/ZakheniAnalyst/ecommerce-s3-snowflake-dbt-pipeline

#### 📊 E-Commerce Data Engineering & Analytics Pipeline (Databricks)
*End-to-end Lakehouse pipeline with governed data and BI reporting*
- **Architecture:** CSV files in a Unity Catalog Volume flow through Bronze, Silver and Gold Delta Lake layers using Spark Declarative Pipelines and Auto Loader, feeding a 5-page Power BI report.
- **Stack:** Databricks, PySpark, SQL, Delta Lake, Unity Catalog, Power BI
- **Highlights:** Schema inference with rescued data handling, deduplication and key-based joins in Silver, and a Gold star schema with daily and monthly sales aggregates. Dashboard pages cover Executive Overview, Sales & Profitability, Customer & Regional Analysis, Marketing, Delivery & Returns, and Product Performance.
- 🔗 Repo: https://github.com/ZakheniAnalyst/ecommerce-spark-declarative-pipeline

#### 🏥 Azure Databricks Healthcare End-to-End Pipeline
*Healthcare data pipeline on Azure Databricks*
- **Repo:** [Azure-Databricks-HealthCare-End-to-End-Pipeline](https://github.com/ZakheniAnalyst/Azure-Databricks-HealthCare-End-to-End-Pipeline)
- **Stack:** Azure, Databricks, PySpark, SQL

### 📚 AnalystLab Africa
Weekly data analytics assignments and projects (Weeks 1 to 5) covering the core analytics workflow.

### 📫 Connect
- LinkedIn: https://www.linkedin.com/in/zakheni-mathonsi-466758335/

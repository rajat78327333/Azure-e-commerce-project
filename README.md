# Azure E-Commerce Data Engineering Project

An end-to-end data engineering project built with **Azure Data Factory (ADF), Azure Data Lake Storage Gen2 (ADLS Gen2), Azure Databricks, PySpark, and Delta Lake**. The project uses public CSV files stored in GitHub as its source and follows the **Medallion Architecture (Bronze, Silver, Gold)**.

> **Project status:** Bronze ingestion is implemented. Silver processing and Delta outputs have been created. ADF failure-alert workflow and a daily schedule trigger have been configured ; Gold and Power BI are planned next.

---

## 1. Architecture

```text
GitHub repository (CSV source)
          |
          v
Azure Data Factory
(metadata-driven ingestion pipeline)
          |
          v
ADLS Gen2 - Bronze
(raw customers, products, sales CSV files)
          |
          v
Azure Databricks + PySpark
(cleaning and transformation)
          |
          v
ADLS Gen2 - Silver
(Delta tables: customers, products, sales)
          |
          v
Gold layer (planned)
(business-ready dimensions, facts and aggregates)
          |
          v
Power BI reporting (planned)
```

### Technologies

| Technology | Purpose |
|---|---|
| Azure Data Factory | Orchestrates and runs metadata-driven ingestion |
| Azure Data Lake Storage Gen2 | Stores Bronze and Silver data |
| Azure Databricks | Processes data using Apache Spark |
| PySpark | Data transformation |
| Delta Lake | Stores Silver data in Delta format |
| GitHub | Hosts the source CSV files and project code |
| Azure Logic Apps | Failure notification workflow |
| Outlook connector | Sends pipeline failure email notifications |

---

## 2. Source Data

The source data is maintained in the GitHub repository `ecommerce-source-data`.

Expected CSV files:

- `customers.csv`
- `products.csv`
- `sales.csv`

The ADF pipeline reads the source files through an HTTP linked service and copies them into ADLS Gen2.

---

## 3. Bronze Layer — Implemented

**Purpose:** Store source data in the lake with minimal changes, preserving the raw input for downstream processing.

### ADF metadata-driven ingestion

The main pipeline is:

`PL_BRONZE_DYNAMIC_LOAD`

The pipeline uses the following flow:

1. **Lookup** — reads the ingestion metadata/configuration.
2. **ForEach** — iterates through the configured source files.
3. **Copy Data** — copies each CSV from GitHub into the corresponding Bronze location in ADLS Gen2.

The Copy activity is named:

`COPY_SOURCE_TO_BRONZE`

This design avoids creating a separate hard-coded Copy activity for every source file. New files can be onboarded by updating the metadata configuration, provided they follow the configured source and destination pattern.

### Bronze storage layout

```text
bronze/
├── customers/
│   └── customers.csv
├── products/
│   └── products.csv
└── sales/
    └── sales.csv
```

An earlier/non-metadata ingestion pipeline, `PL_BRONZE_INGESTION`, is retained as a backup/reference. The metadata-driven pipeline is the main ingestion pipeline.

---

## 4. Silver Layer — Implemented

**Purpose:** Convert raw Bronze data into cleaner, structured data that is suitable for analytics and further business transformations.

Azure Databricks and PySpark are used to read the Bronze CSV files, apply the Silver transformations, and write the outputs in Delta format to the Silver container.

### Silver storage layout

```text
silver/
├── customers/
│   ├── _delta_log/
│   └── part-*.parquet
├── products/
│   ├── _delta_log/
│   └── part-*.parquet
└── sales/
    ├── _delta_log/
    └── part-*.parquet
```


### Example: Read a Silver Delta table

```python
customers_df = (
    spark.read
    .format("delta")
    .load("abfss://silver@strajatecommercedata.dfs.core.windows.net/customers")
)

customers_df.display()
```

Equivalent paths can be used for `products` and `sales`.

---

## 5. ADF Failure Notification 

A failure-notification workflow has been set up using **Azure Logic Apps** and **Outlook**.

- Logic App: `logicapp-adf-failure-alert`
- Logic App trigger: When an HTTP request is received
- ADF Web activity: `Send_Failure_Alert`
- Failure source: `COPY_SOURCE_TO_BRONZE`
- Notification destination: Outlook email
- ADF Fail activity: `MARK_PIPELINE_AS_FAILED`

The intended workflow is:

```text
Copy activity fails
       |
       v
Send_Failure_Alert (HTTP POST to Logic App)
       |
       v
Logic App sends Outlook email
       |
       v
MARK_PIPELINE_AS_FAILED
```

The final end-to-end test, including confirming email delivery and published ADF changes, should be completed before describing this feature as production-validated.



---

## 6. Schedule Trigger — Created

A daily ADF schedule trigger has been configured:

- Trigger name: `TR_ECOMMERCE_DAILY`
- Frequency: Daily
- Interval: Every 1 day
- Intended run time: 9:00 AM
- Time zone: India Standard Time

The intended purpose is to run the GitHub-to-Bronze ingestion pipeline automatically each day. Confirm that the trigger is attached to the correct pipeline, published, and activated before treating scheduled execution as complete.

---

## 7. Gold Layer — Planned

The Gold layer will contain business-ready datasets for reporting and analysis. Proposed outputs:

| Dataset | Purpose |
|---|---|
| `dim_customers` | Customer dimension |
| `dim_products` | Product dimension |
| `fact_sales` | Sales fact table enriched with customer and product information |
| `customer_summary` | Customer-level order and spending metrics |
| `product_performance` | Product-level sales and revenue metrics |

The final Gold transformations and schemas will be based on the actual Silver table columns.

---

## 8. Power BI — Planned

Power BI will be connected to the Gold layer after Gold datasets are implemented and validated. Planned reporting can include:

- Total sales and revenue
- Number of orders
- Product/category performance
- Customer purchase trends
- Top-selling products

---


---

## 10. Setup and Execution Overview

1. Keep the source CSV files in the GitHub source repository.
2. Configure ADF linked services for the HTTP source and ADLS Gen2 destination.
3. Update the ingestion metadata with each source file's URL and destination details.
4. Run `PL_BRONZE_DYNAMIC_LOAD` to copy source files into Bronze.
5. Run the Databricks PySpark transformations to create/update the Silver Delta datasets.
6. Validate row counts, schemas, duplicates, nulls, and Delta output locations.
7. Configure, publish, and test the ADF failure notification and schedule trigger.
8. Implement Gold datasets and connect Power BI in the next phase.

Exact linked-service settings, storage account names, and environment-specific values should be supplied through secure configuration rather than committed credentials.

---


## Current Project Status

| Component | Status |
|---|---|
| GitHub CSV source | Available |
| ADF metadata-driven Bronze ingestion | Implemented |
| ADLS Gen2 Bronze storage | Implemented |
| Databricks Silver processing | Implemented; validate outputs |
| Silver Delta storage | Created |
| Logic App + Outlook failure alert | Configured; end-to-end test pending |
| Daily schedule trigger | Created/configured; attachment, publish and activation to verify |
| Gold layer | Planned |
| Power BI | Planned |

**Next development milestone:** finish validating the ADF alert and schedule trigger, then build the Gold layer from the actual Silver schemas.

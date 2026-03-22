# Medicare Part B Drug Spend Analyzer

A data engineering pipeline that ingests, transforms, and analyzes CMS Medicare Part B 
drug expenditure data to identify high-cost drugs, year-over-year spending trends, and 
anomalous cost increases per beneficiary.

---

## Pipeline Overview

**Data Source:** CMS Medicare Part B Drug Spending Dataset (public, no PHI)  
**Records Processed:** ~1,730 drug-year records  
**Output:** Summary CSV + 3 analytical charts  

### Pipeline Steps

1. **Ingestion** — Load raw CMS CSV, validate schema and column types
2. **Cleaning** — Remove records below CMS reporting threshold (90 rows), extract year from string format
3. **Transformation** — Aggregate by drug and year, merge 2024/2025 for YoY comparison
4. **Anomaly Flagging** — Flag drugs exceeding $10,000 avg spend per beneficiary for review
5. **Output** — Export summary CSV and visualizations for downstream reporting

---

## Key Findings

- **KEYTRUDA** was the highest-spend drug in 2024 at $5.99B total Medicare expenditure
- **LIDOCAINE HCL** showed the largest year-over-year cost increase at +476% per beneficiary
- **ELZONRIS** flagged as highest per-beneficiary cost at ~$1.37M avg spend
- 90 records excluded due to CMS privacy suppression threshold (too few beneficiaries to report)
- 1 outlier removed from YoY analysis (13,000%+ change due to near-zero 2024 baseline)

---

## Visualizations

### Top 10 Drugs by Total Spending (2024)
![Top 10 Spend](top10_spend_2024.png)

### Top 10 Drugs by Cost Increase per Beneficiary (2024 → 2025)
![YoY Change](top10_yoy_change.png)

### High-Cost Drugs Flagged for Review (Avg > $10,000 per Beneficiary)
![High Cost Flags](high_cost_flags.png)

---

## Tech Stack

| Layer | Local (This Repo) | Azure Equivalent |
|---|---|---|
| Ingestion | pandas read_csv | Azure Data Factory |
| Storage | Local CSV | Azure Data Lake Storage Gen2 |
| Transformation | pandas / SQLite | Azure Synapse Analytics |
| Anomaly Flagging | Python threshold logic | Azure Stream Analytics |
| Visualization | matplotlib | Power BI |
| Orchestration | Jupyter Notebook | Azure Data Factory Pipelines |

---

## How This Maps to Azure

In a production healthcare environment this pipeline would be deployed as follows:

- **Azure Data Factory** pulls the CMS dataset on a scheduled trigger and lands it in **ADLS Gen2**
- **Azure Synapse Analytics** runs the transformation and aggregation SQL against the raw layer
- Anomaly flagging logic runs in **Azure Stream Analytics** for real-time alerting on new data
- The summary output feeds a **Power BI** dashboard for clinical ops and finance stakeholders
- Pipeline runs are monitored via **Azure Log Analytics** with alerts on schema drift or threshold breaches

---

## How to Run
```bash
# Install dependencies
pip install jupyter pandas matplotlib

# Launch notebook
jupyter notebook medicare_pipeline.ipynb
```

---

## Data Source

[CMS Medicare Part B Drug Spending Data](https://www.cms.gov/data-research/statistics-trends-and-reports/medicare-provider-utilization-and-payment-data)  
Public dataset — no PHI, no account required.

# Microsoft Fabric Retail Lakehouse

Retail orders move from raw files to clean tables to a daily sales summary, laid out the way you would build it in Microsoft Fabric. The same steps run on a laptop with Pandas and Parquet, so you can check the logic without a Fabric subscription.

I hold the Microsoft Fabric Data Engineer Associate certification (DP-700). This is the lakehouse part of it as something you can open and run. It has not been deployed to a live Fabric tenant.

Daily sales after a run on 500 generated orders:

| order_date | country | completed_orders | revenue | units_sold | average_order_value |
| --- | --- | ---: | ---: | ---: | ---: |
| 2025-01-01 | EG | 14 | 1308.50 | 33 | 93.46 |
| 2025-01-01 | SA | 7 | 683.00 | 18 | 97.57 |
| 2025-01-02 | EG | 14 | 1320.00 | 35 | 94.29 |
| 2025-01-02 | SA | 7 | 681.50 | 17 | 97.36 |

## What is in here

| Capability | Project artifact |
| --- | --- |
| OneLake-oriented layout | `bronze/`, `silver/`, and `gold/` paths under a lakehouse-style workspace |
| Data Engineering | `notebooks/01_bronze_to_silver.py` and `notebooks/02_silver_to_gold.py` |
| Data Factory thinking | `pipelines/retail_daily_pipeline.json` with parameters and activity dependencies |
| Warehouse serving | `sql/gold_views.sql` with business-facing views |
| Data quality | `src/quality.py` and tests for schema, uniqueness, and revenue reconciliation |
| Local reproducibility | `python -m src.pipeline` using Pandas and Parquet |
| Power BI serving | `powerbi/DIRECT_LAKE_SETUP.md` and `powerbi/measures.dax` |

## Architecture

```mermaid
flowchart LR
    A[CSV / API orders] --> B[Bronze Lakehouse]
    B --> C[Fabric Notebook: clean and standardize]
    C --> D[Silver Delta-style table]
    D --> E[Fabric Notebook: business aggregates]
    E --> F[Gold tables and SQL views]
    F --> G[Power BI semantic model]
    C --> H[Data quality checks]
    H -->|fail| I[Quarantine report]
```

## Local quick start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e '.[dev]'
python -m src.generate_sample --rows 500
python -m src.pipeline --input data/orders.csv --output-dir data/warehouse
pytest -q -W error
ruff check .
```

The local run creates Parquet outputs and a quality report. No Azure subscription, secret, or paid service is required for the fallback run.

## Power BI Direct Lake

The `powerbi/` folder contains the practical setup guide and DAX measures for the Power BI report. In a real Fabric workspace, create the semantic model from the Gold Delta table and choose **Direct Lake on OneLake**. The report design includes Executive Pulse, Market Detail, and Data Reliability pages.

## How to open it in Microsoft Fabric

Create a Fabric workspace and a Lakehouse, then upload the files from `data/` into the Files area. The two Python notebook sources are intentionally written in a notebook-friendly style: copy their cells into Fabric notebooks, replace the local paths with Lakehouse `Files/` and `Tables/` paths, and use Spark DataFrames for Delta tables. The pipeline JSON is a design artifact for mapping the same dependency graph to a Fabric Data Factory pipeline.

A practical Fabric implementation would use a workspace with separate Bronze, Silver, and Gold Lakehouses for stronger ownership and access boundaries.

## Repository layout

```text
src/
  generate_sample.py       # deterministic retail order generator
  pipeline.py              # local Bronze -> Silver -> Gold runner
  quality.py               # executable quality checks
notebooks/
  01_bronze_to_silver.py  # Fabric notebook source
  02_silver_to_gold.py    # Fabric notebook source
sql/
  gold_views.sql           # serving layer views
pipelines/
  retail_daily_pipeline.json
architecture/
  fabric-retail-lakehouse.mmd
tests/
  test_pipeline.py
```

## Further reading

- [What is a lakehouse?](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)
- [Medallion architecture in OneLake](https://learn.microsoft.com/en-us/fabric/onelake/onelake-medallion-lakehouse-architecture)

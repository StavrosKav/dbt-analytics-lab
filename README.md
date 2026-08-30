# jaffle_shop — dbt analytics lab

Local **dbt + DuckDB** project: seeds → staging → marts.

Honest wording for a CV / LinkedIn: *hands-on dbt lab*, not production client work.

## Stack

- **dbt-core** + **dbt-duckdb** (no cloud account for this lab)
- Sample data: classic jaffle shop (customers, orders, payments)

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install dbt-core dbt-duckdb
copy profiles\profiles.yml.example profiles\profiles.yml
$env:DBT_PROFILES_DIR = "$PWD\profiles"
```

Linux / macOS: `source .venv/bin/activate` and `cp` instead of `copy`.

## Commands

```powershell
dbt debug          # connection OK?
dbt seed           # load CSVs
dbt run            # build staging + marts
dbt test           # uniqueness / not_null / accepted_values
dbt build          # seed + run + test in one go
```

## Model layers

| Layer | Models | Idea |
|---|---|---|
| **seeds** | `raw_*` CSVs | Raw-ish source |
| **staging** | `stg_customers`, `stg_orders`, `stg_payments` | Rename, light clean |
| **marts** | `dim_customers`, `fct_orders` | Business-ready tables |

## What to say in interviews

> I used dbt to model a small retail dataset with a staging layer and marts (customer dimension + order facts), tests on primary keys, and a local DuckDB warehouse so the full `dbt build` runs offline.

## Next (Week 2–3 of upskill plan)

- Power BI / DAX on `fct_orders` + `dim_customers`
- Optional: port models to Snowflake or BigQuery free tier

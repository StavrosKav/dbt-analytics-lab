# dbt analytics lab

Small dbt project on DuckDB. Data is the jaffle shop sample (customers, orders, payments).

No cloud account. `dbt build` runs fully offline.

## Setup (Windows)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install dbt-core dbt-duckdb
copy profiles\profiles.yml.example profiles\profiles.yml
$env:DBT_PROFILES_DIR = "$PWD\profiles"
```

Linux / macOS: `source .venv/bin/activate` and `cp` instead of `copy`.

`profiles.yml` is gitignored. Use the example file.

## Run

```
dbt debug
dbt build
```

`dbt build` = seed + run + test.

## Models

- `stg_customers`, `stg_orders`, `stg_payments` — rename columns, payments in USD
- `dim_customers` — one row per customer (first/last order, order count)
- `fct_orders` — one row per order with amount paid

Tests: unique / not_null on keys, accepted_values on order status.

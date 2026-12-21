# DataStore360

Data-quality and ETL project for retail store orders: exploratory analysis, automated **data profiling**, a documented **cleaning pipeline** (including GDPR-style pseudonymisation of customer names), and an **Apache Airflow** orchestration setup with Docker Compose, PostgreSQL and Redis.

> Status: the analysis, profiling and cleaning work is complete in the notebooks and mirrored in `src/datastore360/cleaning.py`. The Airflow DAG is a starting scaffold (see Limitations) — the scheduled load into a database is not finished yet.

## Dataset

- `data/raw/store-data-6aa6d7a3f171f140353680.csv` — **10,064 orders × 21 columns** (per `notebooks/EDA.ipynb`): `Row ID`, `Order ID`, order/ship dates, `Ship Mode`, customer ID/name/segment, country/city/state/postal code/region, product ID/category/sub-category/name, `Sales`, `Quantity`, `Discount`, `Profit`.

Issues found during EDA and addressed in cleaning include: 70 duplicated `Row ID` values, exact duplicate rows, 302 unparseable order dates, reversed ship-before-order dates, negative quantities, discounts outside [0, 1], missing values across several columns, and inconsistent category spellings (e.g. `Consumerr`, `Home Ofice`, `Corporrate`, plus lower-case category variants).

## What the project does

| Piece | Where | Details |
| --- | --- | --- |
| EDA | `notebooks/EDA.ipynb` | Shape/missing/duplicates, date validation, numeric quality checks, category inventories, univariate plots, sales & profit by category/region/segment, correlations; ends with the cleaning requirements list |
| Profiling | `notebooks/data_profiling.ipynb` → `reports/rapport_profiling.html` | Full ydata-profiling report on the raw data |
| Cleaning | `notebooks/data_cleaning.ipynb`, mirrored in `src/datastore360/cleaning.py` | See below; writes a post-cleaning profile to `reports/report_cleaning.html` |
| GDPR | `notebooks/gdpr.ipynb` (+ hashing step in `cleaning.py`) | `Customer Name` replaced by its SHA-256 hex digest |
| Orchestration | `dags/datastore_pipeline.py`, `docker-compose.yaml`, `Dockerfile`, `airflow.sh` | Airflow (CeleryExecutor) with PostgreSQL + Redis + Flower; DAG `datastore360_etl`, daily schedule |

### Cleaning rules (notebook / `cleaning.py`)

- Trim whitespace; fix known typos in `Segment`; title-case `Customer Name`, `Category`, `Segment`, `State`, `City`.
- Drop exact duplicates; parse `Order Date`/`Ship Date` and drop rows shipped before ordering.
- Impute missing `Customer Name` from the same `Customer ID`, `Postal Code` from the same `City`.
- Derive `Shipping Days`; cap implausible shipping times (> 90 days) using the median per `Ship Mode`; impute missing `Ship Mode` by closest median shipping time.
- Impute `Quantity`/`Discount`/`Sales` with mode or group medians (by product/sales/quantity), drop rows without `Sales` or `Customer Name`, keep `Quantity > 0`, enforce `Discount ∈ [0, 1]`, drop the `Profit` column.
- Pseudonymise `Customer Name` with SHA-256 before export to `data/processed/store-data-clean.csv` (generated at runtime, not committed).

## Tech stack

- Python (`.python-version` 3.13; `pyproject.toml` allows ≥3.10, <3.15), uv
- Pandas (<3), NumPy, ydata-profiling, Matplotlib/Seaborn (notebooks)
- Apache Airflow — `pyproject.toml` pins `apache-airflow>=3.3.1` for local work, while the `Dockerfile` builds on `apache/airflow:2.9.2-python3.10` and installs `requirements.txt` (currently just pandas)
- Docker Compose stack: PostgreSQL 13, Redis, Airflow webserver/scheduler/worker/init, Flower

## Project structure

```
DataStore360/
├── notebooks/                  # EDA, data_profiling, data_cleaning, gdpr
├── src/datastore360/
│   ├── cleaning.py             # script version of the cleaning + hashing steps
│   ├── extraction.py           # placeholder (empty)
│   └── database.py             # placeholder (empty)
├── dags/datastore_pipeline.py  # Airflow DAG scaffold (daily)
├── data/raw/                   # store orders CSV (10,064 rows)
├── reports/                    # committed ydata-profiling HTML reports
├── logs/                       # committed Airflow scheduler logs from local runs
├── Dockerfile / docker-compose.yaml / airflow.sh
├── documentation.txt           # topic checklist (eda, profiling, cleaning, docker, airflow, uv, gdpr, hashing, …)
└── pyproject.toml / requirements.txt
```

## Getting started

### Notebooks & cleaning script (local)

Prerequisites: Python 3.13 and [uv](https://docs.astral.sh/uv/getting-started/installation/).

```bash
git clone https://github.com/Abd0id/DataStore360.git
cd DataStore360
uv sync
uv run jupyter lab notebooks/
```

Run `EDA.ipynb` → `data_profiling.ipynb` → `data_cleaning.ipynb` → `gdpr.ipynb` (paths are relative to `notebooks/`). The script version, `src/datastore360/cleaning.py`, uses `../../data/...` paths, so run it from inside `src/datastore360/`; it writes `data/processed/store-data-clean.csv`.

### Airflow stack (Docker)

```bash
docker compose up --build
```

Webserver on http://localhost:8080, Flower on http://localhost:5555. `./airflow.sh <command>` runs an Airflow CLI command inside the worker container. Optional variables (with local-dev defaults in the Compose file): `AIRFLOW_IMAGE_NAME`, `AIRFLOW_UID`, `AIRFLOW_GID`, `_AIRFLOW_WWW_USER_USERNAME`, `_AIRFLOW_WWW_USER_PASSWORD`. The committed `.env` only sets `AIRFLOW_UID`/`AIRFLOW_GID`.

There is no automated test suite.

## Limitations & next steps

- `dags/datastore_pipeline.py` is a scaffold: it defines the daily DAG and a single `load_to_staging` task, but it imports a `clean_and_transform` helper that does not exist yet, reads `/opt/airflow/data/store_data.csv` (not the committed raw file name), and does not yet load into PostgreSQL. Finishing the extract → clean → load tasks and wiring the Compose volumes to `data/`/`src/` is the main remaining work.
- `src/datastore360/extraction.py` and `database.py` are empty placeholders.
- SHA-256 hashing of names is pseudonymisation, not anonymisation (names are dictionary-attackable); a keyed HMAC with a managed secret would be the production-grade step.

## Author

Abdellah Idfath ([@Abd0id](https://github.com/Abd0id))

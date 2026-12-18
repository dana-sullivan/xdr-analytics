# xdr-analytics

dbt analytics project for Apparition XDR. This repository (`dana-sullivan/xdr-analytics`) contains only that dbt project. dbt Cloud builds it from the root, where `dbt_project.yml` lives.

The mock application that generates the raw data lives in [`dana-sullivan/apparition-xdr`](https://github.com/dana-sullivan/apparition-xdr). Its simulator, `schema.sql`, `config/unit_economics.toml`, and `analytics/load_to_postgres.py` fill the Postgres schema `apparition_raw`. That application is not part of this repository or the dbt build.

## Layout

- `models/apparition/staging` — views over the Postgres source schema `apparition_raw`
- `models/apparition/intermediate` — views for device-days, rates, ARR, and COGS
- `models/apparition/marts` — tables for active devices, ARR, NRR/GRR, margin, and customer health
- `models/apparition/metrics.md` — definitions the marts implement
- `models/apparition/sources.yml` — source `apparition_raw`
- `tests/apparition` — singular data tests
- `requirements-dbt.txt` — pinned dbt Core and Postgres adapter for a local parse or build

Every model under `models/apparition` is tagged `apparition`. Staging and intermediate models are views. Marts are tables. Models are built in the dbt Cloud environment schema. This project does not set a custom schema. The dbt project name is `apparition` and the profile name is `default`.

## Run

In dbt Cloud, select `tag:apparition`. The job writes to the environment schema. Sources are read from `apparition_raw`.

To parse locally, without a database, install dbt in a virtualenv and point it at a `profiles.yml` kept outside this repo. The profile name is `default`.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements-dbt.txt
dbt parse --profiles-dir /path/to/profiles
```

`profiles.yml`, `.env`, and `target/` are gitignored. Do not commit them.

After the loader in `dana-sullivan/apparition-xdr` has filled `apparition_raw`, build the same selection:

```bash
dbt build --select tag:apparition --profiles-dir /path/to/profiles
```

Loading `apparition_raw` is documented in the mock application repository: https://github.com/dana-sullivan/apparition-xdr/blob/main/apparition-xdr/analytics/README.md

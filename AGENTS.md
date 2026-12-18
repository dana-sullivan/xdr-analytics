# Agent notes

This repository, `dana-sullivan/xdr-analytics`, is the dbt analytics project for Apparition XDR. It contains only that project. The mock application that generates the raw data lives in `dana-sullivan/apparition-xdr` (`https://github.com/dana-sullivan/apparition-xdr`) and is not vendored here.

These notes are for any person or tool working in this repository.

## What must stay stable

dbt Cloud runs `dbt build` from this repository root. Do not rename:

- dbt project name: `apparition` (`dbt_project.yml`)
- profile: `default`
- source: `apparition_raw` (Postgres schema `apparition_raw`)
- model names: `stg_apparition_*`, `int_apparition_*`, `mart_apparition_*`
- singular tests under `tests/apparition`
- the `apparition` tag on every model under `models/apparition`

Staging and intermediate models are views. Marts are tables. Do not set `+schema`. Models build in the dbt Cloud environment schema.

## Layout

- `models/apparition/staging` — views over `apparition_raw`
- `models/apparition/intermediate` — device-days, rates, ARR, and COGS
- `models/apparition/marts` — active devices, ARR, NRR/GRR, margin, and customer health
- `models/apparition/metrics.md` — definitions the marts implement. Update this file when a formula changes, and update the model when this file changes.
- `models/apparition/sources.yml` — source `apparition_raw`
- `tests/apparition` — singular data tests. A passing test returns zero rows.
- `models/apparition/intermediate/_unit_tests.yml` — unit tests
- `macros/`, `seeds/`, `snapshots/`, `analyses/` — present and empty

There is no `packages.yml`. The source project does not depend on a dbt package. Do not add one unless a model change requires it.

## Local commands

Keep `profiles.yml` outside this repository. It is gitignored. The profile name is `default`. Do not commit `profiles.yml`, `.env`, `target/`, `dbt_packages/`, or `logs/`.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements-dbt.txt
dbt parse --profiles-dir /path/to/profiles
```

`dbt build` needs `apparition_raw` already loaded by the mock application. Loading is documented in `dana-sullivan/apparition-xdr`: https://github.com/dana-sullivan/apparition-xdr/blob/main/apparition-xdr/analytics/README.md

```bash
dbt build --select tag:apparition --profiles-dir /path/to/profiles
```

## Working on models

- Use `{{ ref() }}` and `{{ source() }}`. Do not hardcode relation names.
- Follow the existing staging, intermediate, and mart split. Extend an existing model when the grain already matches.
- Keep column tests in the YAML next to the model.
- Dollar amounts are USD unless the column name says otherwise. Division by zero returns null.
- Metric edge cases are specified in `metrics.md`. A mart that diverges from that file is wrong until both are updated together.
- Rate-card files and the loader live in the mock application repository. This project reads the loaded table `apparition_raw.unit_economics_rates`. It does not read a local config file.

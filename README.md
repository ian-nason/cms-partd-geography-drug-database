# cms-partd-geography-drug builder

Builds and publishes the **CMS "Medicare Part D Prescribers - by Geography and
Drug"** public-use files, CY2013-2024 (12 annual editions), as one DuckDB:
`cms-partd-geography-drug.duckdb` — one exact-VARCHAR table per edition at the
grain geography level x geography code x published drug identity
(`Prscrbr_Geo_Lvl`, `Prscrbr_Geo_Cd`, `Brnd_Name`, `Gnrc_Name`; checked and
recorded per edition), plus the `prescribers_by_geography_and_drug` view and
the `sources` pin table.

Published dataset: https://huggingface.co/datasets/Nason/cms-partd-geography-drug-database

Same builder contract, gates, publication tooling and tests as
[`cms-partd-prescribers`](https://github.com/ian-nason/cms-partd-prescribers-database)
(see that README for the full description): frozen `plan.json`, one year at a
time, strict all-VARCHAR faithful copy, suppression blanks preserved as ''
(never NULL, never zero), full-cell equality vs an independent second scan,
deterministic gzip source archives published under `sources/`, datapond-build
exact-identity publication, by-hand `tools/check_source.py`.

Family-specific notes:

- Drug names (`Brnd_Name`/`Gnrc_Name`) were assigned by CMS by linking PDE
  NDCs to a commercially available drug information database; they are
  republished verbatim from the CMS public files. No NDC-level or
  brand-to-NDC mapping is included or invented.
- These summaries aggregate ALL Part D PDEs (not the redacted detail file),
  so the National rows are the year-level controls used to reconcile the
  companion releases.

## Build

```bash
python3 build_database.py --workdir WORK --year 2024
python3 build_database.py --workdir WORK --years 2013-2023
python3 build_database.py --workdir WORK --finalize \
        --build-receipt-out evidence/build-receipt.json
python3 tools/publish.py --db WORK/data/cms-partd-geography-drug.duckdb \
        --coverage "CY2013..CY2024 (12 annual editions)"
```

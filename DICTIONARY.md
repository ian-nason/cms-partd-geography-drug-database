# CMS Medicare Part D Prescribers by Geography and Drug, CY2013-2024 — data dictionary

Source: CMS, "Medicare Part D Prescribers - by Geography and Drug" annual public-use files, CY2013-2024 (https://data.cms.gov/provider-summary-by-type-of-service/medicare-part-d-prescribers/medicare-part-d-prescribers-by-geography-and-drug). Methodology: https://data.cms.gov/sites/default/files/2026-05/MUP_DPR_RY26_20260421_Methodology_508.pdf

Grain: one row per geography level x geography code x published drug identity (`Prscrbr_Geo_Lvl`, `Prscrbr_Geo_Cd`, `Brnd_Name`, `Gnrc_Name`) per calendar-year table; uniqueness of that candidate key is checked and recorded per edition in evidence (see the dataset card for any exceptions). `prescribers_by_geography_and_drug` is a UNION ALL BY NAME view over the 12 annual tables. Row provenance appended per row: `source_year` (INTEGER) and `source_dataset_id` (CMS data-api dataset UUID).

All source columns are exact VARCHAR copies of the official CSV values. Blank cells ('') are CMS values (suppression and the blank National geography code), kept distinct from zeros; no source column contains NULL.

Units - keep these apart, they are different things:
- `Tot_Clms` - Part D claim count (fills incl. refills); `Tot_30day_Fills` - 30-day standardized fill count; `Tot_Day_Suply`/`GE65_Tot_Day_Suply` - days' supply (provider-drug file only); `Tot_Benes` - distinct beneficiaries (suppressed 1-10 -> blank). Beneficiary counts are NOT additive across drugs or rows.
- `Tot_Drug_Cst` - GROSS drug cost in US dollars: ingredient cost + dispensing fee + sales tax, paid by any combination of Medicare, the plan, the beneficiary and third parties. NOT net plan spending (no manufacturer rebates/DIR), NOT Medicare Trust Fund payments, NOT prescriber reimbursement.
- `*_Sprsn_Flag` = '*' marks primary suppression (value 1-10 -> blank) and '#' counter-suppression of the next-lowest category. Do not derive suppressed values by subtraction.
- `LIS_Bene_Cst_Shr` / `NonLIS_Bene_Cst_Shr` - aggregate beneficiary cost-sharing dollars for low-income-subsidy and non-LIS beneficiaries (cost-sharing paid by/for beneficiaries, a component of gross cost).
- `Opioid_Drug_Flag`, `Opioid_LA_Drug_Flag`, `Antbtc_Drug_Flag`, `Antpsyct_Drug_Flag` - Y/N drug-class flags.

Drug brand and generic names were assigned by CMS by linking NDCs to a commercially available drug information database; they are republished here verbatim from the CMS public files. No NDC-level or brand-to-NDC mapping is included or invented.

Source hashes are in the `sources` table (raw CSVs not retained; deterministic gzip archives are published under sources/ in the dataset repo).

## prescribers_by_geography_and_drug_2013

Medicare Part D Prescribers - by Geography and Drug : 2013-12-31

Rows: 106,757

| Column | Type | Nulls | Example | Join |
|--------|------|-------|---------|------|
| Prscrbr_Geo_Lvl | VARCHAR | 0.0% | National |  |
| Prscrbr_Geo_Cd | VARCHAR | 0.0% |  | geography code: blank for National, state FIPS for State rows |
| Prscrbr_Geo_Desc | VARCHAR | 0.0% | Alabama |  |
| Brnd_Name | VARCHAR | 0.0% | 1st Tier Unifine Pentips | published drug brand name (or generic name for non-trademarked drugs); joins cms-partd-provider-drug on (Brnd_Name, Gnrc_Name) within the same year |
| Gnrc_Name | VARCHAR | 0.0% | 0.9 % Sodium Chloride | published generic/chemical name; joins cms-partd-provider-drug within the same year |
| Tot_Prscrbrs | VARCHAR | 0.0% | 1 |  |
| Tot_Clms | VARCHAR | 0.0% | 100 |  |
| Tot_30day_Fills | VARCHAR | 0.0% | 100 |  |
| Tot_Drug_Cst | VARCHAR | 0.0% | 0.12 |  |
| Tot_Benes | VARCHAR | 0.0% |  |  |
| GE65_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Clms | VARCHAR | 0.0% |  |  |
| GE65_Tot_30day_Fills | VARCHAR | 0.0% |  |  |
| GE65_Tot_Drug_Cst | VARCHAR | 0.0% |  |  |
| GE65_Bene_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Benes | VARCHAR | 0.0% |  |  |
| LIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| NonLIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| Opioid_Drug_Flag | VARCHAR | 0.0% | N |  |
| Opioid_LA_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antbtc_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antpsyct_Drug_Flag | VARCHAR | 0.0% | N |  |
| source_year | INTEGER | 0.0% | 2013 | calendar year of the edition; joins across annual tables |
| source_dataset_id | VARCHAR | 0.0% | 9aec2a70-4ef2-438a-bc35-1747fe2492c9 |  |

## prescribers_by_geography_and_drug_2014

Medicare Part D Prescribers - by Geography and Drug : 2014-12-31

Rows: 107,432

| Column | Type | Nulls | Example | Join |
|--------|------|-------|---------|------|
| Prscrbr_Geo_Lvl | VARCHAR | 0.0% | National |  |
| Prscrbr_Geo_Cd | VARCHAR | 0.0% |  | geography code: blank for National, state FIPS for State rows |
| Prscrbr_Geo_Desc | VARCHAR | 0.0% | Alabama |  |
| Brnd_Name | VARCHAR | 0.0% | 1st Tier Unifine Pentips | published drug brand name (or generic name for non-trademarked drugs); joins cms-partd-provider-drug on (Brnd_Name, Gnrc_Name) within the same year |
| Gnrc_Name | VARCHAR | 0.0% | 0.9 % Sodium Chloride | published generic/chemical name; joins cms-partd-provider-drug within the same year |
| Tot_Prscrbrs | VARCHAR | 0.0% | 1 |  |
| Tot_Clms | VARCHAR | 0.0% | 100 |  |
| Tot_30day_Fills | VARCHAR | 0.0% | 100 |  |
| Tot_Drug_Cst | VARCHAR | 0.0% | 0.06 |  |
| Tot_Benes | VARCHAR | 0.0% |  |  |
| GE65_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Clms | VARCHAR | 0.0% |  |  |
| GE65_Tot_30day_Fills | VARCHAR | 0.0% |  |  |
| GE65_Tot_Drug_Cst | VARCHAR | 0.0% |  |  |
| GE65_Bene_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Benes | VARCHAR | 0.0% |  |  |
| LIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| NonLIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| Opioid_Drug_Flag | VARCHAR | 0.0% | N |  |
| Opioid_LA_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antbtc_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antpsyct_Drug_Flag | VARCHAR | 0.0% | N |  |
| source_year | INTEGER | 0.0% | 2014 | calendar year of the edition; joins across annual tables |
| source_dataset_id | VARCHAR | 0.0% | 63099eb4-6c9e-4fec-8c9e-b6b132f1b7f4 |  |

## prescribers_by_geography_and_drug_2015

Medicare Part D Prescribers - by Geography and Drug : 2015-12-31

Rows: 109,032

| Column | Type | Nulls | Example | Join |
|--------|------|-------|---------|------|
| Prscrbr_Geo_Lvl | VARCHAR | 0.0% | National |  |
| Prscrbr_Geo_Cd | VARCHAR | 0.0% |  | geography code: blank for National, state FIPS for State rows |
| Prscrbr_Geo_Desc | VARCHAR | 0.0% | Alabama |  |
| Brnd_Name | VARCHAR | 0.0% | 1st Tier Unifine Pentips | published drug brand name (or generic name for non-trademarked drugs); joins cms-partd-provider-drug on (Brnd_Name, Gnrc_Name) within the same year |
| Gnrc_Name | VARCHAR | 0.0% | 0.9 % Sodium Chloride | published generic/chemical name; joins cms-partd-provider-drug within the same year |
| Tot_Prscrbrs | VARCHAR | 0.0% | 1 |  |
| Tot_Clms | VARCHAR | 0.0% | 100 |  |
| Tot_30day_Fills | VARCHAR | 0.0% | 100 |  |
| Tot_Drug_Cst | VARCHAR | 0.0% | 0.09 |  |
| Tot_Benes | VARCHAR | 0.0% |  |  |
| GE65_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Clms | VARCHAR | 0.0% |  |  |
| GE65_Tot_30day_Fills | VARCHAR | 0.0% |  |  |
| GE65_Tot_Drug_Cst | VARCHAR | 0.0% |  |  |
| GE65_Bene_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Benes | VARCHAR | 0.0% |  |  |
| LIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| NonLIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| Opioid_Drug_Flag | VARCHAR | 0.0% | N |  |
| Opioid_LA_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antbtc_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antpsyct_Drug_Flag | VARCHAR | 0.0% | N |  |
| source_year | INTEGER | 0.0% | 2015 | calendar year of the edition; joins across annual tables |
| source_dataset_id | VARCHAR | 0.0% | 73748d0b-2acb-420a-ac66-27d8e238fdc8 |  |

## prescribers_by_geography_and_drug_2016

Medicare Part D Prescribers - by Geography and Drug : 2016-12-31

Rows: 109,640

| Column | Type | Nulls | Example | Join |
|--------|------|-------|---------|------|
| Prscrbr_Geo_Lvl | VARCHAR | 0.0% | National |  |
| Prscrbr_Geo_Cd | VARCHAR | 0.0% |  | geography code: blank for National, state FIPS for State rows |
| Prscrbr_Geo_Desc | VARCHAR | 0.0% | Alabama |  |
| Brnd_Name | VARCHAR | 0.0% | 1st Tier Unifine Pentips | published drug brand name (or generic name for non-trademarked drugs); joins cms-partd-provider-drug on (Brnd_Name, Gnrc_Name) within the same year |
| Gnrc_Name | VARCHAR | 0.0% | 0.9 % Sodium Chloride | published generic/chemical name; joins cms-partd-provider-drug within the same year |
| Tot_Prscrbrs | VARCHAR | 0.0% | 1 |  |
| Tot_Clms | VARCHAR | 0.0% | 100 |  |
| Tot_30day_Fills | VARCHAR | 0.0% | 100 |  |
| Tot_Drug_Cst | VARCHAR | 0.0% | 0.09 |  |
| Tot_Benes | VARCHAR | 0.0% |  |  |
| GE65_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Clms | VARCHAR | 0.0% |  |  |
| GE65_Tot_30day_Fills | VARCHAR | 0.0% |  |  |
| GE65_Tot_Drug_Cst | VARCHAR | 0.0% |  |  |
| GE65_Bene_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Benes | VARCHAR | 0.0% |  |  |
| LIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| NonLIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| Opioid_Drug_Flag | VARCHAR | 0.0% | N |  |
| Opioid_LA_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antbtc_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antpsyct_Drug_Flag | VARCHAR | 0.0% | N |  |
| source_year | INTEGER | 0.0% | 2016 | calendar year of the edition; joins across annual tables |
| source_dataset_id | VARCHAR | 0.0% | c5b3c840-5eb2-4e4c-ac35-c30995dcb051 |  |

## prescribers_by_geography_and_drug_2017

Medicare Part D Prescribers - by Geography and Drug : 2017-12-31

Rows: 110,802

| Column | Type | Nulls | Example | Join |
|--------|------|-------|---------|------|
| Prscrbr_Geo_Lvl | VARCHAR | 0.0% | National |  |
| Prscrbr_Geo_Cd | VARCHAR | 0.0% |  | geography code: blank for National, state FIPS for State rows |
| Prscrbr_Geo_Desc | VARCHAR | 0.0% | Alabama |  |
| Brnd_Name | VARCHAR | 0.0% | 1st Tier Unifine Pentips | published drug brand name (or generic name for non-trademarked drugs); joins cms-partd-provider-drug on (Brnd_Name, Gnrc_Name) within the same year |
| Gnrc_Name | VARCHAR | 0.0% | 0.9 % Sodium Chloride | published generic/chemical name; joins cms-partd-provider-drug within the same year |
| Tot_Prscrbrs | VARCHAR | 0.0% | 1 |  |
| Tot_Clms | VARCHAR | 0.0% | 100 |  |
| Tot_30day_Fills | VARCHAR | 0.0% | 100 |  |
| Tot_Drug_Cst | VARCHAR | 0.0% | 100.31 |  |
| Tot_Benes | VARCHAR | 0.0% |  |  |
| GE65_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Clms | VARCHAR | 0.0% |  |  |
| GE65_Tot_30day_Fills | VARCHAR | 0.0% |  |  |
| GE65_Tot_Drug_Cst | VARCHAR | 0.0% |  |  |
| GE65_Bene_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Benes | VARCHAR | 0.0% |  |  |
| LIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| NonLIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| Opioid_Drug_Flag | VARCHAR | 0.0% | N |  |
| Opioid_LA_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antbtc_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antpsyct_Drug_Flag | VARCHAR | 0.0% | N |  |
| source_year | INTEGER | 0.0% | 2017 | calendar year of the edition; joins across annual tables |
| source_dataset_id | VARCHAR | 0.0% | 7863e41c-3f6f-4889-93a8-be65e9f3d073 |  |

## prescribers_by_geography_and_drug_2018

Medicare Part D Prescribers - by Geography and Drug : 2018-12-31

Rows: 113,607

| Column | Type | Nulls | Example | Join |
|--------|------|-------|---------|------|
| Prscrbr_Geo_Lvl | VARCHAR | 0.0% | National |  |
| Prscrbr_Geo_Cd | VARCHAR | 0.0% |  | geography code: blank for National, state FIPS for State rows |
| Prscrbr_Geo_Desc | VARCHAR | 0.0% | Alabama |  |
| Brnd_Name | VARCHAR | 0.0% | 1st Tier Unifine Pentips | published drug brand name (or generic name for non-trademarked drugs); joins cms-partd-provider-drug on (Brnd_Name, Gnrc_Name) within the same year |
| Gnrc_Name | VARCHAR | 0.0% | 0.9 % Sodium Chloride | published generic/chemical name; joins cms-partd-provider-drug within the same year |
| Tot_Prscrbrs | VARCHAR | 0.0% | 1 |  |
| Tot_Clms | VARCHAR | 0.0% | 100 |  |
| Tot_30day_Fills | VARCHAR | 0.0% | 100 |  |
| Tot_Drug_Cst | VARCHAR | 0.0% | 100.26 |  |
| Tot_Benes | VARCHAR | 0.0% |  |  |
| GE65_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Clms | VARCHAR | 0.0% |  |  |
| GE65_Tot_30day_Fills | VARCHAR | 0.0% |  |  |
| GE65_Tot_Drug_Cst | VARCHAR | 0.0% |  |  |
| GE65_Bene_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Benes | VARCHAR | 0.0% |  |  |
| LIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| NonLIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| Opioid_Drug_Flag | VARCHAR | 0.0% | N |  |
| Opioid_LA_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antbtc_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antpsyct_Drug_Flag | VARCHAR | 0.0% | N |  |
| source_year | INTEGER | 0.0% | 2018 | calendar year of the edition; joins across annual tables |
| source_dataset_id | VARCHAR | 0.0% | b083c9b6-b841-4676-8d0a-fb03ee1431a1 |  |

## prescribers_by_geography_and_drug_2019

Medicare Part D Prescribers - by Geography and Drug : 2019-12-31

Rows: 114,645

| Column | Type | Nulls | Example | Join |
|--------|------|-------|---------|------|
| Prscrbr_Geo_Lvl | VARCHAR | 0.0% | National |  |
| Prscrbr_Geo_Cd | VARCHAR | 0.0% |  | geography code: blank for National, state FIPS for State rows |
| Prscrbr_Geo_Desc | VARCHAR | 0.0% | Alabama |  |
| Brnd_Name | VARCHAR | 0.0% | 1st Tier Unifine Pentips | published drug brand name (or generic name for non-trademarked drugs); joins cms-partd-provider-drug on (Brnd_Name, Gnrc_Name) within the same year |
| Gnrc_Name | VARCHAR | 0.0% | 0.9 % Sodium Chloride | published generic/chemical name; joins cms-partd-provider-drug within the same year |
| Tot_Prscrbrs | VARCHAR | 0.0% | 1 |  |
| Tot_Clms | VARCHAR | 0.0% | 100 |  |
| Tot_30day_Fills | VARCHAR | 0.0% | 100 |  |
| Tot_Drug_Cst | VARCHAR | 0.0% | 0.04 |  |
| Tot_Benes | VARCHAR | 0.0% |  |  |
| GE65_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Clms | VARCHAR | 0.0% |  |  |
| GE65_Tot_30day_Fills | VARCHAR | 0.0% |  |  |
| GE65_Tot_Drug_Cst | VARCHAR | 0.0% |  |  |
| GE65_Bene_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Benes | VARCHAR | 0.0% |  |  |
| LIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| NonLIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| Opioid_Drug_Flag | VARCHAR | 0.0% | N |  |
| Opioid_LA_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antbtc_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antpsyct_Drug_Flag | VARCHAR | 0.0% | N |  |
| source_year | INTEGER | 0.0% | 2019 | calendar year of the edition; joins across annual tables |
| source_dataset_id | VARCHAR | 0.0% | 73a6335e-f16f-4c81-a84b-6b5a986e2bf8 |  |

## prescribers_by_geography_and_drug_2020

Medicare Part D Prescribers - by Geography and Drug : 2020-12-31

Rows: 115,410

| Column | Type | Nulls | Example | Join |
|--------|------|-------|---------|------|
| Prscrbr_Geo_Lvl | VARCHAR | 0.0% | National |  |
| Prscrbr_Geo_Cd | VARCHAR | 0.0% |  | geography code: blank for National, state FIPS for State rows |
| Prscrbr_Geo_Desc | VARCHAR | 0.0% |  |  |
| Brnd_Name | VARCHAR | 0.0% | 1st Tier Unifine Pentips | published drug brand name (or generic name for non-trademarked drugs); joins cms-partd-provider-drug on (Brnd_Name, Gnrc_Name) within the same year |
| Gnrc_Name | VARCHAR | 0.0% | 0.9 % Sodium Chloride | published generic/chemical name; joins cms-partd-provider-drug within the same year |
| Tot_Prscrbrs | VARCHAR | 0.0% | 1 |  |
| Tot_Clms | VARCHAR | 0.0% | 100 |  |
| Tot_30day_Fills | VARCHAR | 0.0% | 100 |  |
| Tot_Drug_Cst | VARCHAR | 0.0% | 100.07 |  |
| Tot_Benes | VARCHAR | 0.0% |  |  |
| GE65_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Clms | VARCHAR | 0.0% |  |  |
| GE65_Tot_30day_Fills | VARCHAR | 0.0% |  |  |
| GE65_Tot_Drug_Cst | VARCHAR | 0.0% |  |  |
| GE65_Bene_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Benes | VARCHAR | 0.0% |  |  |
| LIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| NonLIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| Opioid_Drug_Flag | VARCHAR | 0.0% | N |  |
| Opioid_LA_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antbtc_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antpsyct_Drug_Flag | VARCHAR | 0.0% | N |  |
| source_year | INTEGER | 0.0% | 2020 | calendar year of the edition; joins across annual tables |
| source_dataset_id | VARCHAR | 0.0% | 83891e77-99cf-4865-b60a-97703b916e09 |  |

## prescribers_by_geography_and_drug_2021

Medicare Part D Prescribers - by Geography and Drug : 2021-12-31

Rows: 114,891

| Column | Type | Nulls | Example | Join |
|--------|------|-------|---------|------|
| Prscrbr_Geo_Lvl | VARCHAR | 0.0% | National |  |
| Prscrbr_Geo_Cd | VARCHAR | 0.0% |  | geography code: blank for National, state FIPS for State rows |
| Prscrbr_Geo_Desc | VARCHAR | 0.0% | Alabama |  |
| Brnd_Name | VARCHAR | 0.0% | 1st Tier Unifine Pentips | published drug brand name (or generic name for non-trademarked drugs); joins cms-partd-provider-drug on (Brnd_Name, Gnrc_Name) within the same year |
| Gnrc_Name | VARCHAR | 0.0% | 0.9 % Sodium Chloride | published generic/chemical name; joins cms-partd-provider-drug within the same year |
| Tot_Prscrbrs | VARCHAR | 0.0% | 1 |  |
| Tot_Clms | VARCHAR | 0.0% | 100 |  |
| Tot_30day_Fills | VARCHAR | 0.0% | 100 |  |
| Tot_Drug_Cst | VARCHAR | 0.0% | 0.09 |  |
| Tot_Benes | VARCHAR | 0.0% |  |  |
| GE65_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Clms | VARCHAR | 0.0% |  |  |
| GE65_Tot_30day_Fills | VARCHAR | 0.0% |  |  |
| GE65_Tot_Drug_Cst | VARCHAR | 0.0% |  |  |
| GE65_Bene_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Benes | VARCHAR | 0.0% |  |  |
| LIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| NonLIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| Opioid_Drug_Flag | VARCHAR | 0.0% | N |  |
| Opioid_LA_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antbtc_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antpsyct_Drug_Flag | VARCHAR | 0.0% | N |  |
| source_year | INTEGER | 0.0% | 2021 | calendar year of the edition; joins across annual tables |
| source_dataset_id | VARCHAR | 0.0% | 7dda2a9d-034a-446a-b4b3-e1254e0127b2 |  |

## prescribers_by_geography_and_drug_2022

Medicare Part D Prescribers - by Geography and Drug : 2022-12-30

Rows: 115,396

| Column | Type | Nulls | Example | Join |
|--------|------|-------|---------|------|
| Prscrbr_Geo_Lvl | VARCHAR | 0.0% | National |  |
| Prscrbr_Geo_Cd | VARCHAR | 0.0% |  | geography code: blank for National, state FIPS for State rows |
| Prscrbr_Geo_Desc | VARCHAR | 0.0% | Alabama |  |
| Brnd_Name | VARCHAR | 0.0% | 1st Tier Unifine Pentips | published drug brand name (or generic name for non-trademarked drugs); joins cms-partd-provider-drug on (Brnd_Name, Gnrc_Name) within the same year |
| Gnrc_Name | VARCHAR | 0.0% | 0.9 % Sodium Chloride | published generic/chemical name; joins cms-partd-provider-drug within the same year |
| Tot_Prscrbrs | VARCHAR | 0.0% | 1 |  |
| Tot_Clms | VARCHAR | 0.0% | 100 |  |
| Tot_30day_Fills | VARCHAR | 0.0% | 100 |  |
| Tot_Drug_Cst | VARCHAR | 0.0% | 0 |  |
| Tot_Benes | VARCHAR | 0.0% |  |  |
| GE65_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Clms | VARCHAR | 0.0% |  |  |
| GE65_Tot_30day_Fills | VARCHAR | 0.0% |  |  |
| GE65_Tot_Drug_Cst | VARCHAR | 0.0% |  |  |
| GE65_Bene_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Benes | VARCHAR | 0.0% |  |  |
| LIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| NonLIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| Opioid_Drug_Flag | VARCHAR | 0.0% | N |  |
| Opioid_LA_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antbtc_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antpsyct_Drug_Flag | VARCHAR | 0.0% | N |  |
| source_year | INTEGER | 0.0% | 2022 | calendar year of the edition; joins across annual tables |
| source_dataset_id | VARCHAR | 0.0% | 1fc57194-a51d-4864-aee6-de0889488151 |  |

## prescribers_by_geography_and_drug_2023

Medicare Part D Prescribers - by Geography and Drug : 2023-12-31

Rows: 115,936

| Column | Type | Nulls | Example | Join |
|--------|------|-------|---------|------|
| Prscrbr_Geo_Lvl | VARCHAR | 0.0% | National |  |
| Prscrbr_Geo_Cd | VARCHAR | 0.0% |  | geography code: blank for National, state FIPS for State rows |
| Prscrbr_Geo_Desc | VARCHAR | 0.0% |  |  |
| Brnd_Name | VARCHAR | 0.0% | 1st Tier Unifine Pentips | published drug brand name (or generic name for non-trademarked drugs); joins cms-partd-provider-drug on (Brnd_Name, Gnrc_Name) within the same year |
| Gnrc_Name | VARCHAR | 0.0% | 0.9 % Sodium Chloride | published generic/chemical name; joins cms-partd-provider-drug within the same year |
| Tot_Prscrbrs | VARCHAR | 0.0% | 1 |  |
| Tot_Clms | VARCHAR | 0.0% | 100 |  |
| Tot_30day_Fills | VARCHAR | 0.0% | 100 |  |
| Tot_Drug_Cst | VARCHAR | 0.0% | 100.43 |  |
| Tot_Benes | VARCHAR | 0.0% |  |  |
| GE65_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Clms | VARCHAR | 0.0% |  |  |
| GE65_Tot_30day_Fills | VARCHAR | 0.0% |  |  |
| GE65_Tot_Drug_Cst | VARCHAR | 0.0% |  |  |
| GE65_Bene_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Benes | VARCHAR | 0.0% |  |  |
| LIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| NonLIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| Opioid_Drug_Flag | VARCHAR | 0.0% | N |  |
| Opioid_LA_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antbtc_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antpsyct_Drug_Flag | VARCHAR | 0.0% | N |  |
| source_year | INTEGER | 0.0% | 2023 | calendar year of the edition; joins across annual tables |
| source_dataset_id | VARCHAR | 0.0% | 3463648b-1971-478d-84ca-80cadc758153 |  |

## prescribers_by_geography_and_drug_2024

Medicare Part D Prescribers - by Geography and Drug : 2024-12-01

Rows: 117,661

| Column | Type | Nulls | Example | Join |
|--------|------|-------|---------|------|
| Prscrbr_Geo_Lvl | VARCHAR | 0.0% | National |  |
| Prscrbr_Geo_Cd | VARCHAR | 0.0% |  | geography code: blank for National, state FIPS for State rows |
| Prscrbr_Geo_Desc | VARCHAR | 0.0% |  |  |
| Brnd_Name | VARCHAR | 0.0% | 1st Tier Unifine Pentips | published drug brand name (or generic name for non-trademarked drugs); joins cms-partd-provider-drug on (Brnd_Name, Gnrc_Name) within the same year |
| Gnrc_Name | VARCHAR | 0.0% | 0.9 % Sodium Chloride | published generic/chemical name; joins cms-partd-provider-drug within the same year |
| Tot_Prscrbrs | VARCHAR | 0.0% | 1 |  |
| Tot_Clms | VARCHAR | 0.0% | 100 |  |
| Tot_30day_Fills | VARCHAR | 0.0% | 100 |  |
| Tot_Drug_Cst | VARCHAR | 0.0% | 100.15 |  |
| Tot_Benes | VARCHAR | 0.0% |  |  |
| GE65_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Clms | VARCHAR | 0.0% |  |  |
| GE65_Tot_30day_Fills | VARCHAR | 0.0% |  |  |
| GE65_Tot_Drug_Cst | VARCHAR | 0.0% |  |  |
| GE65_Bene_Sprsn_Flag | VARCHAR | 0.0% |  |  |
| GE65_Tot_Benes | VARCHAR | 0.0% |  |  |
| LIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| NonLIS_Bene_Cst_Shr | VARCHAR | 0.0% | 0 |  |
| Opioid_Drug_Flag | VARCHAR | 0.0% | N |  |
| Opioid_LA_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antbtc_Drug_Flag | VARCHAR | 0.0% | N |  |
| Antpsyct_Drug_Flag | VARCHAR | 0.0% | N |  |
| source_year | INTEGER | 0.0% | 2024 | calendar year of the edition; joins across annual tables |
| source_dataset_id | VARCHAR | 0.0% | c8ea3f8e-3a09-4fea-86f2-8902fb4b0920 |  |

## sources

Pinned source identity: one row per ingested CMS public-use CSV (URL, version tag, SHA-256, bytes, data-api UUID; raw CSVs not retained, gzip archives published under sources/)

Rows: 12

| Column | Type | Nulls | Example | Join |
|--------|------|-------|---------|------|
| table_name | VARCHAR | 0.0% | prescribers_by_geography_and_drug_2013 |  |
| year | INTEGER | 0.0% | 2013 |  |
| version_tag | VARCHAR | 0.0% | RY21_P04_V10 |  |
| api_id | VARCHAR | 0.0% | 1fc57194-a51d-4864-aee6-de0889488151 |  |
| api_id_alias | VARCHAR | 91.7% | 9b4c142c-69cc-4a96-a09a-7cf2ba7f5816 |  |
| url | VARCHAR | 0.0% | https://data.cms.gov/sites/default/files/2021-08/MUP_DPR_RY21_P04_V10_DY13_Ge... |  |
| csv_sha256 | VARCHAR | 0.0% | 155212b8ec0e143728dc6be7df23a5d58335406bde6f44f7b16ebd8a3f316633 |  |
| csv_bytes | BIGINT | 0.0% | 12937088 |  |
| gzip_sha256 | VARCHAR | 0.0% | 02aa467e1560d20ba6bc84f3a597caccc069d7817170536c5a355231676b453c |  |
| gzip_bytes | BIGINT | 0.0% | 4660225 |  |
| retrieved_utc | VARCHAR | 0.0% | 2026-12-23T01:58:42Z |  |
| raw_retained | BOOLEAN | 0.0% | false |  |

# Paid to Be Replaced? Generative AI Exposure and Wages of Tertiary Graduates in Switzerland

**Group V** · Data Science Methods for Management, University of Lausanne, 2026-2027

**Authors:** Jetemira Cetaj, Nagham Essaafi, Luca Frangioni, Timour Roubakine

The report structure is based on the course template by [Ilia Azizi](https://github.com/Unco3892/datascience-template).

## Question

Among tertiary-educated workers in Switzerland, how is occupational exposure to generative AI associated with wages, and does it improve wage prediction beyond standard determinants? We link the Swiss Household Panel (SHP, 2016-2024) with the ILO (2025) generative-AI exposure index through 4-digit ISCO-08 codes.

## Repository structure

| Folder / file | Content |
|---|---|
| `report/report.qmd` | Main Quarto file (title, abstract, appendices); includes the sections below |
| `report/sections/` | `_setup`, `_introduction`, `_data`, `_eda`, `_analysis`, `_conclusion` |
| `report/references.bib` | Bibliography |
| `src/01_shp_cleaning.py` | Cleans the SHP files and saves `data/processed/shp_population_income.parquet` |
| `src/ilo_aggregate.py`, `src/ess_data.py`, `src/eha_data.py` | Build the public tables in `data/processed/` |
| `src/analysis_data.py` | Loads the cleaned SHP data and adds the ILO exposure scores (used by the report) |
| `src/02_isco4_merge.ipynb` | Step-by-step notebook showing how the 4-digit ISCO add-on is merged with the ILO index (documentation only; the report uses `src/analysis_data.py`) |
| `data/raw/` | Public raw files (ILO, ESS, EHA) |
| `data/processed/` | Processed public tables |

## Data access

The SHP microdata cannot be shared (FORS user contract), so they are **not** in this repository. To reproduce the report, request access on [SWISSUbase](https://www.swissubase.ch) and place the following files in `data/raw/SHP/` (ignored by Git):

- `shplong_p_user.dta`, `shplong_h_user.dta`, `imputed_income_pers_long_shp.dta` (SHP Stata release);
- `SHP_EXT_ISCO4_OCCUPA_USER.dta` (4-digit ISCO codes, additional contract).

## Reproduce the report

```bash
python -m pip install -r requirements.txt
python src/ilo_aggregate.py        # ILO tables (already in data/processed/)
python src/ess_data.py             # ESS tables (already in data/processed/)
python src/eha_data.py             # EHA tables (already in data/processed/)
python src/01_shp_cleaning.py      # cleaned SHP file (needs the SHP files above)
quarto render report/report.qmd    # report.html (code folded by default)
```

All scripts are run from the root of the repository. Rendering takes a few minutes (10 person-level splits for several models).

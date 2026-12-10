# SnowPredict: Can machine learning predict the best time for a ski vacation?

**CS 1090a / AC 209a · Milestone 4 · Project group #8**
Livia Jonnatan (AC 209a) · Jiwon Kim (CS 1090a) · Jihoon Park (AC 209a)

For any date in the ski season (1 December to 30 April), how well can a model trained on earlier winters predict a 0–100 ski-condition index 7 days ahead at seven Canadian resorts? Which inputs drive the prediction, and does it beat the historical day-of-season average?

*Full project repository (MS2 and MS3 notebooks): https://github.com/LiviaJonnatan/snowpredict*

## What is in this zip

```
cs1090a_ms4_main_group08.ipynb   the main notebook: loads the data, runs the whole pipeline, produces every reported result
requirements.txt                 exact package versions (same as uv.lock in the repository)
README.md                        this file
data/
  README.md                      what each cached result file is, and what the input table is
  results/                       cached model results written by the notebook, so the grader does not have to refit
  weather_daily_wide.csv         the input table
```

The notebook is self-contained: it does not import from the repository's `src/` folder or from the MS2/MS3 notebooks. The cells it reuses from Milestone 3 are copied into Section 1.

## How to run

1. **Environment.** Python 3.13.
   `pip install -r requirements.txt` (or, in the repository, `uv sync`).
   The first code cell, `%pip install --quiet -r requirements.txt`, is commented out. Uncomment it to install from inside Jupyter.
2. **Data.** The notebook reads one file, `data/weather_daily_wide.csv`, which is included. Everything else is derived inside the notebook.
3. **Run.** Open the notebook and use *Restart kernel and run all*. Paths are relative to the folder that holds the notebook, so keep the folder layout above.

**Run time.** With the `data/results/` caches present (as shipped): about 3 minutes on two cores. From an empty `data/results/` folder: about 4 hours, most of it the ensemble grids (Section 3) and the PyMC sampler (Section 4). The caches are optional: every cached result is recomputed by the code in the notebook when its file is missing, so delete any file in `data/results/` to recompute that part from scratch. The notebook needs no network access.

## What the notebook does, by section

| Section | Content |
| --- | --- |
| 1 | Setup: the Milestone 3 pipeline (index, feature table, reference forecasts, expanding-window folds), copied unchanged |
| 2 | The benchmark: the seven Milestone 3 baselines on the same validation folds |
| 3 | Tree ensembles: bagging, random forest, AdaBoost, histogram gradient boosting, XGBoost. Trials on the training winters, then cross-validation |
| 4 | Bayesian hierarchical model with resort-varying slopes (PyMC) |
| 5 | **AC 209a method:** generalized additive model (pyGAM), its tuning, and its fitted curves |
| 6 | Blends and stacking |
| 7 | Model selection on the eight validation winters |
| 8 | The sealed test: seasons 2024–2026, scored once |
| 9 | What drives the prediction: grouped permutation importance |
| 10 | Prediction intervals: split conformal prediction |
| 11 | Sensitivity to the index definition |
| 12 | The answer, limitations and next steps |

## Conventions

Seasons are named by the year they end (season 2016 = December 2015 to April 2016). Training seasons 2006–2020, validation 2021–2023, development 2006–2023, test 2024–2026. The test seasons are never touched before the single scoring in Section 8. Random seed 2026 throughout. Error metric: mean absolute error and "skill" is 1 − MAE(model) / MAE(historical average).

## Data source and citations

Weather: Open-Meteo Historical Weather API (ERA5-Land reanalysis), https://open-meteo.com/, free, no key. All other sources, including the use of generative AI for debugging and wording, are listed in the References section at the end of the MS4 notebook and in the final report.

## About the full repository

Everything below describes the complete project repository at https://github.com/LiviaJonnatan/snowpredict (Milestones 2–4). This zip contains only the Milestone 4 notebook and its data, so the MS2/MS3 notebooks and the raw-data pipeline mentioned here are not included.

## Repository Structure
```
snowpredict/
├── README.md ← this file: project overview, milestones, how to run
├── MS2.ipynb ← Milestone 2: get, parse, clean and explore the data; writes data/weather_daily_wide.csv
├── MS3.ipynb ← Milestone 3: EDA, feature table, expanding-window pipeline, baseline models (ridge + 6 others)
├── MS4.ipynb ← Milestone 4: advanced models, model selection, sealed test, drivers, intervals, sensitivity, answer
├── data/
│ ├── README.md ← how to get the data without calling the API, and what each file is
│ ├── raw/ ← 462 raw JSON responses, one per resort/point/year (gitignored, ~390 MB)
│ ├── raw_manifest.csv ← what was downloaded, when, and file sizes (gitignored)
│ ├── weather_hourly_long.parquet ← one row per resort, point, hour (gitignored)
│ ├── weather_daypart_long.parquet ← one row per resort, point, date, daypart (gitignored)
│ ├── weather_daily_wide.csv ← one row per resort, point, date; input of MS3 and MS4 (gitignored)
│ ├── ski_season_clean.csv ← Dec–Apr rows only, with season, split and ski index (gitignored)
│ └── results/ ← cached model results written by MS3 and MS4 (gitignored; optional, see below)
├── pyproject.toml ← project metadata and dependencies (uv)
├── requirements.txt ← same dependencies for pip users
└── uv.lock
```

## How to run the full pipeline

The notebooks run in order, each from the output of the previous one. Every notebook runs top to bottom without manual steps.

1. **Data** (`MS2.ipynb`): either call the API or unzip the raw JSON from Google Drive into `data/raw/` (see `data/README.md`). Running MS2 writes `data/weather_daily_wide.csv`, which is the only input MS3 and MS4 need.
2. **Milestone 3** (`MS3.ipynb`): about 15 minutes from scratch on two cores. Fits the seven baseline models on eight expanding-window validation winters (2016–2023) and writes its fold results to `data/results/`.
3. **Milestone 4** (`MS4.ipynb`): about 4 hours from scratch on two cores (the ensemble grids and the PyMC sampler are most of it), or about 3 minutes if `data/results/` already holds the MS4 caches. Reuses the MS3 fold results as the benchmark, fits the advanced models, selects per target, and scores the sealed test seasons 2024–2026 once.

**Caches (included in this zip).** Every heavy result is saved under `data/results/` the first time it is computed, so re-running a notebook does not refit. The folder is gitignored and optional: delete it (or any single file in it) to recompute from scratch. Nothing in the notebooks depends on a cache being present. The notebooks do not detect stale caches, so delete the matching file after changing the code that produced it.

**Environment.** Python 3.13. Install with `uv sync` or `pip install -r requirements.txt`.

**Conventions shared by MS3 and MS4.** Seasons are named by the year they end (season 2016 = December 2015 to April 2016). Training seasons 2006–2020, validation 2021–2023, development 2006–2023, test 2024–2026. The test seasons are never touched before the single final scoring in MS4. Random seed 2026 throughout.

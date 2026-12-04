# Data

- `data/raw/` contains all the JSON files from the API call for each `resort/point/year` and is gitignored.
- The parsed data (see below for details) is saved in `data/` and is gitignored. It can be built from running **section 1.3** in the MS2 notebook.
- `data/results/` holds cached model results written by the MS3 and MS4 notebooks and is gitignored (see the bottom of this file).

## Running without network (make an API call)

To run the MS2 notebook without making any API call, follow these steps:
1. Clone this repo
2. Download the zip folder from Google Drive
3. Unzip it into `data/raw`. Now you should have `data/raw/<resort_point_year>.json` files.
4. Run the notebook without hitting the API. The first few output you should see:

```
[ 22/462] Whistler Blackcomb/base: fetched 0, cached 22, failed 0
[ 44/462] Whistler Blackcomb/mid: fetched 0, cached 44, failed 0
...
Done. 0 fetched this run, 462 already cached, 0 failed and still needed.
Raw JSON on disk: 386.0 MB across 462 files
```
And now, check if you have `data/raw_manifest.csv`.

The files are huge and took multiple API calls to successfully get the data. So, ensure you downloaded the zip folder and put it in the right place.

# Parsing

The parse produce three tables, each derived from the previous one. You should see three files from running **section 1.3** in the MS2 notebook.

| File | Purpose |
| ----- | ----- |
| `data/weather_hourly_long.parquet` | hourly aggregate, re-aggregate later |
| `data/weather_daypart_long.parquet` | daypart-level |
| `data/weather_daily_wide.csv` | daily block + daypart summaries as columns. **The only input MS3 and MS4 read.** One row per resort, elevation point and calendar day, 2006-2026, no missing values. |
| `data/ski_season_clean.csv` | Dec-Apr rows, 2006-2026 seasons with `split` and `ski_index`. Built in section 3 of MS2 notebook. |

# Model result caches (`data/results/`)

MS3 and MS4 save every heavy computation here the first time it runs, so re-running a notebook reuses the result instead of refitting. The folder is created automatically and is gitignored. The notebooks do not need it to run. Delete the whole folder, or one file, to recompute that part from scratch.

| Files | Written by | What they hold |
| ----- | ----- | ----- |
| `check_*.csv` | MS3 section 3.2 and 6.1 | leave-one-season-out design checks on the training seasons (smoothing window, lag sets, days-since threshold, kNN grid, tree leaf size, coefficient stability) |
| `ms3_cv_<target>.csv`, `ms3_cvpred_<target>.parquet` | MS3 section 6.3 | fold scores and out-of-fold predictions of the seven baselines on the eight validation winters. Reused by MS4 as the benchmark |
| `ms3_delta_ridge.csv` | MS3 section 7.4 | the deviation-from-climatology variant |
| `ms4_check_*.csv`, `ms4_check_boosting_curves.parquet` | MS4 section 3.1 and 5.1 | preliminary trials that fix the ensemble and GAM grids |
| `ms4adv_cv_*`, `ms4gam_cv_*` (+ `cvpred` parquet) | MS4 sections 3.2 and 5.2 | fold scores and predictions of the ensembles and the GAM |
| `hier_index.nc` | MS4 section 4 | the PyMC posterior of the hierarchical model (netCDF) |
| `ms4_test_*`, `ms4_testpred_*` | MS4 section 8 | the single scoring of the sealed test seasons 2024-2026 |
| `ms4_importance_*.csv` | MS4 section 9 | grouped out-of-fold permutation importance |
| `ms4_sensitivity*.csv` | MS4 section 11 | results under alternative index definitions |

Run times from an empty folder on two cores: MS3 about 15 minutes, MS4 about 4 hours. With the caches present: MS3 under a minute, MS4 about 3 minutes.

Caches are not checked against the code that produced them. If you change a setting (a grid, a feature, the smoothing window), delete the files that depend on it before re-running, or the old result will be shown.
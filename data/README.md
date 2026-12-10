# Data: Final Submission

The notebook reads exactly one input file and writes its caches to `results/`.

## `weather_daily_wide.csv` (the input)

One row per resort, elevation point (base, mid, high) and calendar day, 2006–2026. 164,241 rows × 97 columns. No missing values. It is the output of the Milestone 2 notebook (`MS2.ipynb`), built from 462 raw Open-Meteo JSON responses.

The file is included in this zip.

> The raw JSON (386 MB) is not needed to run the Milestone 4 notebook. To rebuild the CSV from the raw files, see [Running without network](#running-without-network-make-an-api-call) below.

## `results/` (caches written by the MS4 notebook)

Every heavy computation is saved here the first time it runs, so re-running reuses the result instead of refitting. The notebook recomputes any file that is missing, so the folder is optional. Delete a file to recompute that part. With the folder as shipped the notebook runs in about 3 minutes. From an empty folder, about 4 hours on two cores.

| Files | Written in | What they hold |
| --- | --- | --- |
| `check_*.csv` | Section 1 (copied from MS3) | leave-one-season-out design checks on the training seasons: smoothing window, lag sets, days-since threshold, kNN grid, tree leaf size, coefficient stability |
| `ms3_cv_<target>.csv`, `ms3_cvpred_<target>.parquet` | Section 2 | fold scores and out-of-fold predictions of the seven Milestone 3 baselines on the eight validation winters (the benchmark) |
| `ms3_delta_ridge.csv` | Section 2 | the deviation-from-climatology ridge variant |
| `ms4_check_rf_*.csv`, `ms4_check_boosting.csv`, `ms4_check_boosting_curves.parquet` | Section 3.1 | preliminary trials that fix the ensemble settings and grids |
| `ms4adv_cv_<target>.csv`, `ms4adv_cvpred_<target>.parquet` | Section 3.2 | fold scores and predictions of the five ensembles |
| `hier_index.nc` | Section 4 | the PyMC posterior of the hierarchical model (netCDF, needs `h5netcdf`) |
| `ms4_check_gam_lambda.csv` | Section 5.1 | the GAM smoothing-penalty trial |
| `ms4gam_cv_<target>.csv`, `ms4gam_cvpred_<target>.parquet` | Section 5.2 | fold scores and predictions of the GAM |
| `ms4_test_<target>.csv`, `ms4_testpred_<target>.parquet` | Section 8 | the single scoring of the sealed test seasons 2024–2026, all models |
| `ms4_importance_index.csv`, `ms4_importance_depth.csv` | Section 9 | grouped out-of-fold permutation importance |
| `ms4_sensitivity.csv`, `ms4_sensitivity_resort.csv` | Section 11 | results under alternative index definitions |

`<target>` is `y_ski_index` or `y_snow_depth_mean_am`.

Caches are not checked against the code that produced them: if you change a setting (a grid, a feature, the smoothing window), delete the files that depend on it before re-running, or the old result will be shown.

## Running without network (make an API call)

To run the MS2 notebook without making any API call, follow these steps:
1. Clone this repo
2. Download the zip folder from [Google Drive](https://drive.google.com/file/d/1Uiq8u6BNzvv_2aBrz4tDBLN_AQpXyeE3/view?usp=share_link)
3. Unzip it into `data/raw`. Now you should have `data/raw/<resort_point_year>.json` files.
4. Run the MS2 notebook without hitting the API. The first few output you should see:

```
[ 22/462] Whistler Blackcomb/base: fetched 0, cached 22, failed 0
[ 44/462] Whistler Blackcomb/mid: fetched 0, cached 44, failed 0
...
Done. 0 fetched this run, 462 already cached, 0 failed and still needed.
Raw JSON on disk: 386.0 MB across 462 files
```
And now, check if you have `data/raw_manifest.csv`.

The files are huge and took multiple API calls to successfully get the data. So, ensure you downloaded the zip folder and put it in the right place.

## Parsing

The parse produce three tables, each derived from the previous one. You should see three files from running **section 1.3** in the MS2 notebook.

| File | Purpose |
| ----- | ----- |
| `data/weather_hourly_long.parquet` | hourly aggregate, re-aggregate later |
| `data/weather_daypart_long.parquet` | daypart-level |
| `data/weather_daily_wide.csv` | daily block + daypart summaries as columns. **The only input MS3 and MS4 read.** One row per resort, elevation point and calendar day, 2006-2026, no missing values. |
| `data/ski_season_clean.csv` | Dec-Apr rows, 2006-2026 seasons with `split` and `ski_index`. Built in section 3 of MS2 notebook. |

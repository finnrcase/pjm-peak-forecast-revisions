# Do Grid Demand Forecast Revisions Improve Accuracy? Evidence from PJM

The newer forecast lowered mean absolute error from **603.15 to 405.37 MW** on five verified, equally weighted zone comparisons for target summer **2025**. Four zones improved and COMED worsened. The paired mean gain, calculated before rounding the individual scores, was **197.77 MW**. [Notebook 17 · Coverage, scorecard and project brief](notebooks/17_held_out_pjm_results_and_project_brief.ipynb)

| Forecast | MAE (MW) | RMSE (MW) |
| --- | ---: | ---: |
| Older | 603.15 | 805.69 |
| Newer | 405.37 | 579.23 |
| Fixed halfway update | 457.45 | 643.74 |
| As-of prior peak | 854.02 | 1,297.78 |

The 2025 holdout has 15 matched rows. Ten have the four benchmarks, and five have verified publication dates for both forecasts. The primary score uses one 2022 → 2023 vintage pair per zone, the same weather-normalized 2025 outcome across all four benchmarks, and a prior peak documented by the newer forecast’s issue date. The revised 2024 PDF has a cover revision date and an unverified posting date for the specific forecast values. Pairs that depend on its timing are excluded from the score. The ten-row audit includes repeated zone-summer outcomes and is a coverage count.

This is a single-summer descriptive comparison. A whole-summer bootstrap would always redraw 2025, and leaving it out would leave no holdout. The score supports no cross-summer or causal claim. The committed records also lack a validated match to revision-time large-customer demand adjustments.

## Data and provenance

[Notebook 00](notebooks/00_pjm_records_and_clean_comparisons.ipynb) constructs a pilot with 30 matched pairs across five zones in 2023–2025, plus 15 logged exclusions from the 45 candidate keys. That pilot supplies the descriptive exercises. The study sequence also uses explicitly simulated or controlled examples for inference and identification. [Notebook 18](notebooks/18_mixed_final_review.ipynb) is the one-question-at-a-time review queue.

- [Paired forecasts and outcomes](data/processed/pjm_forecast_pairs.csv)
- [Logged exclusions](data/processed/pjm_pair_exclusions.csv)
- [Source manifest with SHA-256, dates and table locations](data/processed/pjm_source_manifest.csv)

Publication dates are tied to the documented edition and can differ from the calendar vintage label. The 2025 scoring outcome comes from the 2026 Table F-3 records, with a rounded-MW cross-check against the historic workbook. That retrospective outcome is used only to score forecasts. The review reconciled the committed extractions and manifest against the scoring arithmetic. The original PDFs and workbooks were unavailable for re-extraction.

## Reproduce from the committed CSVs

Run commands from the repository root. Use a scratch checkout to preserve the committed notebook outputs and PNGs when running with `--inplace`. Notebooks 01–18 can start from the three committed CSVs or their generated teaching data. They require no raw PJM downloads or intermediate notebook runs.

```sh
python3 -m pip install numpy pandas scipy matplotlib nbclient ipykernel
export MPLBACKEND=Agg
jupyter execute --timeout=180 --inplace notebooks/01_*.ipynb
for notebook in notebooks/0[4-9]_*.ipynb notebooks/1[0-8]_*.ipynb; do
  jupyter execute --timeout=180 --inplace "$notebook" || exit 1
done
```

This path was rerun on Python 3.14.4 with NumPy 2.4.4, pandas 3.0.2, SciPy 1.17.1, Matplotlib 3.10.9, nbclient 0.11.0 and ipykernel 7.2.0. All 16 reruns matched the committed cell outputs, including nine regenerated PNGs. Notebooks 01–09 write their figure files under `figures/notebook_XX/` when run. Later plots and the scorecard are saved inline.

For Notebooks 02–03, use an environment whose notebook kernel can import `statsmodels.api`. The earlier setup specified `statsmodels==0.15.0`. Statsmodels was absent on the audit machine, so that pin and fresh execution of 02–03 remain unverified in this environment. The committed outputs are available for both.

```sh
python3 -c 'import statsmodels.api'
MPLBACKEND=Agg jupyter execute --timeout=180 --inplace notebooks/02_*.ipynb
MPLBACKEND=Agg jupyter execute --timeout=180 --inplace notebooks/03_*.ipynb
```

## Rebuild the pilot from original sources

Run Notebook 00 before the other notebooks for a full source rebuild. It reads the pinned source files from ignored `data/raw/` if present and requests missing files from the URLs in the notebook. It checks the three download hashes before extraction and writes the paired CSV, exclusions and source manifest to `data/processed/`. If a source changed or is incomplete, use the exact pinned archive or workbook. Keep the saved extracts for offline scoring.

The raw prerequisites are `previous-load-forecast-reports.zip`, `weather-normalized-peaks.xlsx` and `2026-load-report-tables.xlsx`. Imports worked with openpyxl 3.1.5 and PyMuPDF 1.27.2.2. The files were absent from the checkout and no sources were downloaded during the audit, so the raw-data rebuild and download availability remain unverified.

```sh
python3 -m pip install openpyxl pymupdf
jupyter execute --timeout=1800 --inplace notebooks/00_pjm_records_and_clean_comparisons.ipynb
```

<details>
<summary>Tracked figures from Notebooks 01–09</summary>

- [Figure 1 · Matched absolute errors](figures/notebook_01/01_absolute_errors.png)
- [Figure 2 · Distribution of revision gains](figures/notebook_01/02_revision_gain_distribution.png)
- [Figure 3 · Leave-one-summer-out means](figures/notebook_01/03_leave_one_summer_out.png)
- [Figure 1 · PJM updates and corrections](figures/notebook_02/01_announced_update_and_correction_needed.png)
- [Figure 2 · Mean and prediction intervals](figures/notebook_02/02_mean_and_prediction_intervals.png)
- [Figure 1 · PJM revision gains by zone](figures/notebook_03/01_revision_gains_by_zone.png)
- [Figure 2 · Simulated group regression lines](figures/notebook_03/02_common_and_group_specific_slopes.png)
- [Figure 3 · Simulated means by schedule](figures/notebook_03/03_group_by_schedule_interaction.png)
- [Figure 1 · Revision gain and marginal slope](figures/notebook_04/01_pjm_quadratic_and_marginal_slope.png)
- [Figure 1 · Residuals versus fitted values](figures/notebook_05/01_residuals_vs_fitted.png)
- [Figure 1 · WLS residuals on two scales](figures/notebook_06/01_wls_residuals.png)
- [Figure 1 · Residuals in time order](figures/notebook_07/01_ordered_residuals.png)
- [Figure 1 · Regression diagnostics](figures/notebook_08/01_regression_diagnostics.png)
- [Figure 1 · Fitted line and residual leverage](figures/notebook_09/01_ols_fit_and_leverage.png)

</details>

## Notebook index

- [00 · PJM Records and Clean Comparisons](notebooks/00_pjm_records_and_clean_comparisons.ipynb)
- [01 · Forecast Errors, Descriptive Statistics, and Uncertainty](notebooks/01_forecast_errors_descriptive_statistics_and_uncertainty.ipynb)
- [02 · Ordinary Least Squares (OLS), Model Fit, and Inference](notebooks/02_ols_model_fit_and_inference.ipynb)
- [03 · Dummies, Group Effects, ANOVA, and Chow](notebooks/03_dummies_group_effects_anova_and_chow.ipynb)
- [04 · Marginal Effects and Transformations](notebooks/04_marginal_effects_and_transformations.ipynb)
- [05 · Heteroskedasticity Tests](notebooks/05_heteroskedasticity_tests.ipynb)
- [06 · Robust Standard Errors, WLS, and GLS](notebooks/06_robust_standard_errors_wls_and_gls.ipynb)
- [07 · Serial Correlation and HAC](notebooks/07_serial_correlation_and_hac.ipynb)
- [08 · Residual Shape, Specification, and Collinearity](notebooks/08_residual_shape_specification_and_collinearity.ipynb)
- [09 · Outliers, Leverage, and Influence](notebooks/09_outliers_leverage_and_influence.ipynb)
- [10 · Model Selection, Prediction, and Explainability](notebooks/10_model_selection_prediction_and_explainability.ipynb)
- [11 · Missing Data and Sample Design](notebooks/11_missing_data_and_sample_design.ipynb)
- [12 · Panel Data and Fixed Effects](notebooks/12_panel_data_and_fixed_effects.ipynb)
- [13 · Random Effects and Panel Model Selection](notebooks/13_random_effects_and_panel_model_selection.ipynb)
- [14 · Causal Design and Difference-in-Differences](notebooks/14_causal_design_and_difference_in_differences.ipynb)
- [15 · Instrumental Variables and 2SLS](notebooks/15_instrumental_variables_and_2sls.ipynb)
- [16 · Simultaneous Supply and Demand](notebooks/16_simultaneous_supply_and_demand.ipynb)
- [17 · Held-Out PJM Results and Project Brief](notebooks/17_held_out_pjm_results_and_project_brief.ipynb)
- [18 · Mixed Final Review](notebooks/18_mixed_final_review.ipynb)

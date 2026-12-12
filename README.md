# Do Grid Demand Forecast Revisions Improve Accuracy? Evidence from PJM

When PJM revises its summer electricity peak forecast, does accuracy improve? We compare successive annual forecasts for the same PJM zone and target summer against the same eventual weather-normalized peak. The held-out comparison uses the older forecast, newer forecast, fixed halfway update, and latest weather-normalized peak publicly available at the newer forecast’s issue date. All four are scored on the same five verified 2025 zone rows. The available records do not support an association analysis for large-customer adjustments.

## Current status

- [Notebook 00](notebooks/00_pjm_records_and_clean_comparisons.ipynb) has been run and verified. The pilot pairs 30 successive forecasts across five PJM zones for summers 2023–2025. The Dominion 2025 example is a data check. Notebook 17 reports the verified holdout comparison.
- [Notebook 01](notebooks/01_forecast_errors_descriptive_statistics_and_uncertainty.ipynb) has been run and verified. It summarizes forecast errors on the matched sample and assesses sensitivity using leave-one-summer-out estimates and a whole-summer bootstrap.
- [Notebook 02](notebooks/02_ols_model_fit_and_inference.ipynb) has been run and verified. It fits a descriptive regression to PJM revisions and uses simulated data to compare model fit, tests, and intervals.
- [Notebook 03](notebooks/03_dummies_group_effects_anova_and_chow.ipynb) has been run and verified. It compares PJM revision gains by zone and uses simulated data to demonstrate group regression, analysis of variance, pairwise contrasts, and the Chow test.
- [Notebook 04](notebooks/04_marginal_effects_and_transformations.ipynb) has been run and verified. It covers marginal slopes and transformation tests.
- [Notebook 05](notebooks/05_heteroskedasticity_tests.ipynb) has been run and verified. It compares residual plots and heteroskedasticity tests.
- [Notebook 06](notebooks/06_robust_standard_errors_wls_and_gls.ipynb) has been run and verified. It compares robust standard errors and covariance-based fits.
- [Notebook 07](notebooks/07_serial_correlation_and_hac.ipynb) has been run and verified. It covers serial correlation diagnostics and HAC standard errors.
- [Notebook 08](notebooks/08_residual_shape_specification_and_collinearity.ipynb) has been run and verified. It covers residual shape, mean specification, and collinearity diagnostics.
- [Notebook 09](notebooks/09_outliers_leverage_and_influence.ipynb) has been run and verified. It covers outlier screens, leverage, and influence diagnostics.
- [Notebook 10](notebooks/10_model_selection_prediction_and_explainability.ipynb) has been run and verified. It covers model selection, validation, and local attribution.
- [Notebook 11](notebooks/11_missing_data_and_sample_design.ipynb) has been run and verified. It covers coverage audits and estimation with missing outcomes.
- [Notebook 12](notebooks/12_panel_data_and_fixed_effects.ipynb) has been run and verified. It audits PJM panel coverage and illustrates fixed effects on synthetic data.
- [Notebook 13](notebooks/13_random_effects_and_panel_model_selection.ipynb) has been run and verified. It compares panel estimators and model tests on synthetic data.
- [Notebook 14](notebooks/14_causal_design_and_difference_in_differences.ipynb) has been run and verified. It illustrates difference-in-differences and assignment checks on synthetic data.
- [Notebook 15](notebooks/15_instrumental_variables_and_2sls.ipynb) has been run and verified. It illustrates 2SLS and instrument diagnostics on synthetic data.
- [Notebook 16](notebooks/16_simultaneous_supply_and_demand.ipynb) has been run and verified. It illustrates structural supply and demand with synthetic markets.
- [Notebook 17](notebooks/17_held_out_pjm_results_and_project_brief.ipynb) has been run and verified. It reports the publication-date audit and common-sample 2025 scorecard.
- [Notebook 18](notebooks/18_mixed_final_review.ipynb) has been run and verified. It provides mixed active-recall checkpoints for Notebooks 00–17.

## Reproduce the pilot

From the repository root, install the Python dependencies and execute Notebook 00. The notebook downloads the public PJM sources into an ignored cache and checks their hashes.

```sh
python3 -m pip install pandas openpyxl pymupdf nbclient ipykernel
jupyter execute --timeout=1800 --inplace notebooks/00_pjm_records_and_clean_comparisons.ipynb
```

- [Paired forecasts and outcomes](data/processed/pjm_forecast_pairs.csv)
- [Excluded comparisons](data/processed/pjm_pair_exclusions.csv)
- [Public source manifest](data/processed/pjm_source_manifest.csv)

## Reproduce Notebook 01

Run from the repository root with the paired CSV from Notebook 00.

```sh
python3 -m pip install pandas numpy matplotlib nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/01_forecast_errors_descriptive_statistics_and_uncertainty.ipynb
```

- [Figure 1 · Matched absolute errors](figures/notebook_01/01_absolute_errors.png)
- [Figure 2 · Distribution of revision gains](figures/notebook_01/02_revision_gain_distribution.png)
- [Figure 3 · Leave-one-summer-out means](figures/notebook_01/03_leave_one_summer_out.png)

## Reproduce Notebook 02

Run from the repository root with the paired CSV from Notebook 00.

```sh
python3 -m pip install pandas numpy matplotlib scipy statsmodels==0.15.0 nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/02_ols_model_fit_and_inference.ipynb
```

- [Figure 1 · PJM updates and corrections](figures/notebook_02/01_announced_update_and_correction_needed.png)
- [Figure 2 · Mean and prediction intervals](figures/notebook_02/02_mean_and_prediction_intervals.png)

## Reproduce Notebook 03

Run from the repository root with the paired CSV from Notebook 00.

```sh
python3 -m pip install pandas numpy matplotlib scipy statsmodels==0.15.0 nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/03_dummies_group_effects_anova_and_chow.ipynb
```

- [Figure 1 · PJM revision gains by zone](figures/notebook_03/01_revision_gains_by_zone.png)
- [Figure 2 · Simulated group regression lines](figures/notebook_03/02_common_and_group_specific_slopes.png)
- [Figure 3 · Simulated means by schedule](figures/notebook_03/03_group_by_schedule_interaction.png)

## Reproduce Notebook 04

Run from the repository root with the paired CSV from Notebook 00.

```sh
python3 -m pip install pandas numpy matplotlib scipy nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/04_marginal_effects_and_transformations.ipynb
```

- [Figure 1 · Revision gain and marginal slope](figures/notebook_04/01_pjm_quadratic_and_marginal_slope.png)

## Reproduce Notebook 05

Run from the repository root with the paired CSV from Notebook 00.

```sh
python3 -m pip install pandas numpy matplotlib scipy nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/05_heteroskedasticity_tests.ipynb
```

- [Figure 1 · Residuals versus fitted values](figures/notebook_05/01_residuals_vs_fitted.png)

## Reproduce Notebook 06

Run from the repository root with the paired CSV from Notebook 00.

```sh
python3 -m pip install pandas numpy matplotlib scipy nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/06_robust_standard_errors_wls_and_gls.ipynb
```

- [Figure 1 · WLS residuals on two scales](figures/notebook_06/01_wls_residuals.png)

## Reproduce Notebook 07

Run from the repository root with the paired CSV from Notebook 00.

```sh
python3 -m pip install pandas numpy matplotlib scipy nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/07_serial_correlation_and_hac.ipynb
```

- [Figure 1 · Residuals in time order](figures/notebook_07/01_ordered_residuals.png)

## Reproduce Notebook 08

Run from the repository root with the paired CSV from Notebook 00.

```sh
python3 -m pip install pandas numpy matplotlib scipy nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/08_residual_shape_specification_and_collinearity.ipynb
```

- [Figure 1 · Regression diagnostics](figures/notebook_08/01_regression_diagnostics.png)

## Reproduce Notebook 09

Run from the repository root with the paired CSV from Notebook 00.

```sh
python3 -m pip install pandas numpy matplotlib scipy nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/09_outliers_leverage_and_influence.ipynb
```

- [Figure 1 · Fitted line and residual leverage](figures/notebook_09/01_ols_fit_and_leverage.png)

## Reproduce Notebook 10

Run from the repository root with the paired CSV from Notebook 00.

```sh
python3 -m pip install pandas numpy nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/10_model_selection_prediction_and_explainability.ipynb
```

## Reproduce Notebook 11

Run from the repository root with the paired and exclusions CSVs from Notebook 00.

```sh
python3 -m pip install pandas numpy nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/11_missing_data_and_sample_design.ipynb
```

## Reproduce Notebook 12

Run from the repository root with the paired CSV from Notebook 00.

```sh
python3 -m pip install pandas numpy scipy nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/12_panel_data_and_fixed_effects.ipynb
```

## Reproduce Notebook 13

Run from the repository root. This notebook generates its own synthetic data.

```sh
python3 -m pip install pandas numpy scipy matplotlib nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/13_random_effects_and_panel_model_selection.ipynb
```

## Reproduce Notebook 14

Run from the repository root. This notebook generates its own synthetic data.

```sh
python3 -m pip install pandas numpy scipy matplotlib nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/14_causal_design_and_difference_in_differences.ipynb
```

## Reproduce Notebook 15

Run from the repository root. This notebook generates its own synthetic data.

```sh
python3 -m pip install pandas numpy scipy nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/15_instrumental_variables_and_2sls.ipynb
```

## Reproduce Notebook 16

Run from the repository root. This notebook generates its own synthetic data.

```sh
python3 -m pip install pandas numpy scipy matplotlib nbclient ipykernel
jupyter execute --timeout=180 --inplace notebooks/16_simultaneous_supply_and_demand.ipynb
```

## Reproduce Notebook 17

Run from the repository root with Notebook 00’s committed paired CSV, exclusions and source manifest. No downloads are needed.

```sh
python3 -m pip install pandas numpy matplotlib nbclient ipykernel
MPLBACKEND=Agg jupyter execute --timeout=180 --inplace notebooks/17_held_out_pjm_results_and_project_brief.ipynb
```

## Reproduce Notebook 18

Run from the repository root with NumPy, SciPy, nbclient and ipykernel available.

```sh
jupyter execute --timeout=180 --inplace notebooks/18_mixed_final_review.ipynb
```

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

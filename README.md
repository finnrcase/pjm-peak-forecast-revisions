# Do Grid Demand Forecast Revisions Improve Accuracy? Evidence from PJM

**Finn Case · Energy forecasting and grid planning**

Grid planners update peak-demand forecasts as new information arrives. This project tests whether PJM's newer forecast came closer to the same zone's eventual summer peak and whether adopting the full revision beat a simpler halfway update.

**Summer 2025 result.** Across five PJM zones with verified release dates, the newer forecast cut mean absolute error by **33%**, from **603.15 MW to 405.37 MW**. Four zones improved. Dominion had the largest gain, about **755 MW**, and COMED's error increased by **178 MW**.

[Results and source checks](notebooks/17_held_out_pjm_results_and_project_brief.ipynb) · [Data pipeline](notebooks/00_pjm_records_and_clean_comparisons.ipynb) · [Reproducibility](docs/reproducibility.md)

![Horizontal bar chart of the newer forecast's reduction in absolute error by zone. AEP +310 MW, BGE +16 MW, COMED −178 MW, Dominion +755 MW, PECO +86 MW.](figures/pjm_2025_revision_gain_by_zone.png)

*Positive values indicate a reduction in absolute error. The chart compares the 2022 and 2023 report vintages for summer 2025.*

## Benchmark results

| Forecast for summer 2025 | MAE (MW) | RMSE (MW) |
| --- | ---: | ---: |
| **Newer PJM forecast** | **405.37** | **579.23** |
| Fixed halfway update | 457.45 | 643.74 |
| Older PJM forecast | 603.15 | 805.69 |
| Latest prior peak available at the update date | 854.02 | 1,297.78 |

Each method is scored against the same eventual weather-normalized peak in each zone. The five zones receive equal weight. The halfway benchmark averages the older and newer forecasts. The prior-peak benchmark uses the latest same-basis peak documented by the newer forecast's release date.

## Data and evaluation design

1. **Build a dated forecast dataset.** Extract summer-peak forecasts and historical peaks from PJM PDFs and Excel workbooks. Match adjacent annual forecasts by zone, target summer, and peak definition. The pilot yielded 30 matched pairs and 15 documented exclusions across five zones for summers 2023–2025.
2. **Check what was available at the time.** The 2025 holdout contained 15 matched rows. Ten had inputs for all four benchmarks and five also had verified release dates for both forecasts. The other rows rely on a revised 2024 PDF whose posting date remains unresolved. The headline comparison uses one 2022 → 2023 vintage pair per zone.
3. **Score against a common outcome.** Use weather-normalized zonal summer peaks from PJM's 2026 Table F-3 for retrospective scoring. Cross-check the reported peaks against a separate historical workbook and compare the benchmarks using MAE and RMSE.

[Matched forecasts and outcomes](data/processed/pjm_forecast_pairs.csv) · [Exclusion log](data/processed/pjm_pair_exclusions.csv) · [Source manifest](data/processed/pjm_source_manifest.csv)

## What the evidence supports

The full revision performed best on the verified 2025 sample. The direction and size of the gain varied by zone. The five zones share one target summer, so the comparison cannot establish performance across years. Estimating the role of large-customer adjustments would require matching those adjustments to the affected zones and forecast vintages as of their release dates.

## Reproduce the headline results

Run from the repository root using the committed CSVs.

```sh
python3 -m pip install numpy pandas matplotlib nbclient ipykernel
MPLBACKEND=Agg jupyter execute --timeout=180 notebooks/17_held_out_pjm_results_and_project_brief.ipynb
```

[Rebuild the source dataset and rerun the notebooks](docs/reproducibility.md) · [Econometrics appendix](docs/econometrics-appendix.md)

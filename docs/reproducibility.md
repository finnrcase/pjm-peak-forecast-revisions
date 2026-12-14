# Reproducibility

[Project overview](../README.md) · [Results notebook](../notebooks/17_held_out_pjm_results_and_project_brief.ipynb) · [Econometrics appendix](econometrics-appendix.md)

## Headline evaluation

The [results notebook](../notebooks/17_held_out_pjm_results_and_project_brief.ipynb) reads three committed CSVs. It checks that forecast editions and publication dates match the source manifest, applies the timing and coverage rules, and recomputes the scorecard and zone chart. The README chart is exported from the notebook's saved output.

| Input | Purpose |
| --- | --- |
| [Matched forecasts and outcomes](../data/processed/pjm_forecast_pairs.csv) | Zone, target summer, forecast vintages, MW values, outcome, and as-of prior peak |
| [Exclusion log](../data/processed/pjm_pair_exclusions.csv) | Why a candidate pair was excluded |
| [Source manifest](../data/processed/pjm_source_manifest.csv) | Source URLs, SHA-256 hashes, dates, and table locations |

## Execute from the committed CSVs

Run commands from the repository root. Use a scratch checkout to preserve the committed notebook outputs and PNGs when running with `--inplace`. Notebooks 01–18 can start from the three committed CSVs or their generated teaching data. They require no raw PJM downloads or intermediate notebook runs.

```sh
python3 -m pip install numpy pandas scipy matplotlib nbclient ipykernel
export MPLBACKEND=Agg
jupyter execute --timeout=180 --inplace notebooks/01_*.ipynb
for notebook in notebooks/0[4-9]_*.ipynb notebooks/1[0-8]_*.ipynb; do
  jupyter execute --timeout=180 --inplace "$notebook" || exit 1
done
```

This path was rerun on Python 3.14.4 with NumPy 2.4.4, pandas 3.0.2, SciPy 1.17.1, Matplotlib 3.10.9, nbclient 0.11.0 and ipykernel 7.2.0. All 16 reruns matched the committed cell outputs, including nine regenerated PNGs. Notebooks 01–09 with figure exports write under `figures/notebook_XX/`. Later plots and the scorecard are saved inline.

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

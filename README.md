# Forecasting 10-Year Treasury Excess Returns

I built a Python backtest to test whether the U.S. Treasury yield curve predicts the next year’s excess return on a 10-year Treasury. The project partially replicates the yield-curve forecasts in Bianchi, Büchner, and Tamoni (2021) and applies the forecast timing in the authors’ published correction. [Original paper](https://doi.org/10.1093/rfs/hhaa062) · [Corrigendum](https://doi.org/10.1093/rfs/hhaa098)

## Results

All five models had higher mean squared forecast error than the expanding historical mean. Three-component PCR came closest to the benchmark, with an out-of-sample R² of **−0.13%**. All models were scored against the same **348 monthly realized returns**.

| Model | Replication R² | Corrected Table R1 R² |
|---|---:|---:|
| Principal component regression, 3 components | **−0.13%** | +3.40% |
| Partial least squares, 3 components | −20.74% | −15.70% |
| Ridge, validation-tuned | −10.05% | −10.80% |
| Lasso, validation-tuned | −12.99% | −15.60% |
| Random Forest, fixed settings | −26.45% | −5.00% |

The fixed forest uses 300 trees and a maximum depth of three. The comparison uses the corrigendum’s 10-year column. Each replication score measures the change in mean squared error relative to the historical-mean forecast. [Corrected Table R1](https://doi.org/10.1093/rfs/hhaa098)

## Forecast design

1. **Construct the inputs and target.** Use monthly Liu–Wu zero-coupon yields from August 1971 through December 2018. Build ten predictors from the one-year yield and nine implied one-year forward rates. The target is the log excess return from buying a 10-year Treasury and selling it one year later. [Liu–Wu yield data](https://sites.google.com/view/jingcynthiawu/yield-data)
2. **Match the information available at each forecast.** The original analysis admitted some returns that were still in progress. This implementation follows the corrigendum and includes a training return only if `return_end_month <= forecast_month`. A January 1989 forecast uses January 1989 rates and is scored on the return ending in January 1990. Its latest eligible training return ends in January 1989. [Corrigendum research design](https://doi.org/10.1093/rfs/hhaa098)
3. **Refit monthly and evaluate on common dates.** Expand the training window each month. For Ridge and Lasso, select the penalty on a chronological validation block and apply the return-availability rule at its first forecast date. Score all models on returns ending January 1990 through December 2018 using `R²_OOS = 1 − MSE(model) / MSE(historical mean)`.

## Notebooks

| Notebook | Work |
|---|---|
| [01 · Prepare data](01_prepare_data.ipynb) | Build the dated predictors and 12-month excess returns. |
| [02 · PCR](02_PCA.ipynb) | Generate the expanding historical mean and three-component PCR forecasts. |
| [03 · PLS](03_PLS.ipynb) | Fit three-component partial least squares in each training window. |
| [04 · Ridge and Lasso](04_Ridge_Lasso.ipynb) | Select penalties on historical validation data and refit before forecasting. |
| [05 · Fixed Random Forest](05_FixedRandomForest.ipynb) | Fit a 300-tree forest with fixed depth and score it against the same benchmark. |

This repository contains my notebooks and their forecast outputs from a course group project. A teammate contributed a separately tuned Random Forest to the group project.

## Reproduce the backtest

Tested with **Python 3.14.7**. From the repo root, create a virtual environment and install the pinned dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Open the repo folder in VS Code with the Jupyter extension and select `.venv` as the notebook kernel. Run the notebooks in numeric order. To regenerate the data, download the monthly `LW_monthly.xlsx` workbook from the [Liu–Wu data page](https://sites.google.com/view/jingcynthiawu/yield-data) and put it in `data/raw/` before running notebook 01. You can also start with notebook 02 using the included [`model_data.csv`](model_data.csv).

The [historical-mean](benchmark_forecasts.csv), [PCR](pcr_forecasts.csv), [PLS](pls_forecasts.csv), [Ridge and Lasso](ridge_lasso_tuned_forecasts.csv), and [Random Forest](rf_forecasts.csv) CSVs contain the individual forecasts. Join on `forecast_month` and `return_end_month` to audit the comparison.

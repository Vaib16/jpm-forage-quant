# J.P. Morgan Quantitative Research – Virtual Experience (Forage)

Python notebooks from the J.P. Morgan Quantitative Research job simulation on Forage, covering commodity price estimation and retail credit risk.

| Notebook | Task | What it does |
|---|---|---|
| `T1_JPM_Forage.ipynb` | Natural gas price estimation | Regression on log prices with a linear trend and annual seasonality (sine/cosine terms); daily curve extended one year past the data; `estimate_price(date)` for any date; seasonality and residual diagnostics |
| `Credit Risk JPM.ipynb` | Loan default prediction | Logistic regression and random forest models for probability of default (PD), evaluated with ROC-AUC; PD converted to expected loss with a 10% recovery rate |
| `JPM_FICO_Bucket.ipynb` | FICO score bucketing | Groups FICO scores into 5 rating buckets (1 = best) using quantiles, 1-D k-means (squared error) and a log-likelihood method that sets boundaries by default rate; compares counts and default rates per bucket |

## Tech stack
Python · pandas · NumPy · scikit-learn · matplotlib · Jupyter

## How to run
1. Download the task data from Forage and save it in `data/` (`Nat_Gas.csv`, `Task 3 and 4_Loan_Data.csv`).
2. Open a notebook and run all cells.

## Note
The datasets belong to the Forage programme and are not included in this repository.

# Mortgage Portfolio Stress Testing and Explainable AI

**Mohamed Hafez — research-learning portfolio, December 2026**

A synthetic-data study of mortgage portfolio vulnerability under income, interest-rate and collateral shocks, with an illustrative loss model and a separate explainable-credit-classification experiment. All balances are in illustrative AED. No bank, customer, or employer data are used.

## Research questions

- How do common macro shocks affect debt burden, negative equity, and joint vulnerability?
- How do correlated hypothetical shocks change vulnerable portfolio exposure?
- How do two classifiers compare on synthetic default labels, and how can logistic model scores be explained?

## Quick start

**Google Colab (recommended)**
1. Open [Google Colab](https://colab.research.google.com/), upload `Mortgage_Portfolio_Stress_Testing_and_Explainable_AI.ipynb` and run all cells in order.
2. If a dependency is unavailable, install it in a separate cell using `!pip install -r requirements.txt` after uploading the requirements file (or install the missing package directly).
3. In Section 9, edit the three form inputs and rerun the cell. Interest-rate changes are in basis points (100 bp = 1 percentage point).

**Local Jupyter**

```bash
python -m venv .venv
# Activate the environment using the command appropriate for your operating system.
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter notebook Mortgage_Portfolio_Stress_Testing_and_Explainable_AI.ipynb
```

All inputs are generated inside the notebook from deterministic seeds (42 and 2026). No download of research data is required. Package versions can change final classifier results slightly. The SHAP package is used when present; the notebook also implements the exact independent linear attribution formula if it is absent.

## Architecture

1. Amortisation engine and synthetic portfolio construction.
2. Four deterministic macro stress tests and 2,000 correlated Monte Carlo draws.
3. Illustrative loan-level PD × LGD × EAD loss calculations.
4. Logistic regression vs histogram gradient boosting on synthetic default labels, held-out evaluation and calibration diagnostics.
5. SHAP model-score decomposition and paired stratified bootstrap of the fixed holdout predictions.
6. Plotly scenario dashboard with fixed original-LTV segments and cross-section consistency tests.

## Reference results (original Colab run)

| Metric | Baseline | Moderate | Adverse | Severe |
|---|---:|---:|---:|---:|
| High DBR loans (%) | 30.41 | 48.97 | 68.85 | 84.23 |
| Negative equity loans (%) | 0.00 | 0.00 | 26.28 | 81.14 |
| Joint vulnerability (%) | 0.00 | 0.00 | 21.25 | 70.83 |
| Illustrative ECL (AED million) | 34.35 | 71.17 | 207.17 | 797.69 |
| ECL / exposure (%) | 0.35 | 0.73 | 2.13 | 8.21 |

The portfolio has 10,000 loans and about AED 9.71bn outstanding. Monte Carlo vulnerable exposure averaged 8.44% with a 95th percentile of 45.93%. That is a share of outstanding balances susceptible to joint stress, not a credit-loss VaR.

| Synthetic default classifier | Test ROC-AUC | Average precision | Brier score |
|---|---:|---:|---:|
| Logistic regression | 0.8138 | 0.5203 | 0.1055 |
| Histogram gradient boosting | 0.8086 | 0.5101 | 0.1067 |

The paired AUC difference 95% bootstrap interval was approximately [−0.0037, 0.0135]; it included zero. This does not establish a statistically significant difference, nor equivalence. The bootstrap is conditional on the fitted models and this synthetic test set. SHAP explains model behavior on artificially generated defaults, not causal effects.

The CSV files in `results/` record the cleaned notebook's headless verification run; exact numbers can differ slightly from the original Colab reference because of package versions. `validation.json` records the tested environment and its limits. `dashboard_severe.html` is a self-contained demonstration of the severe scenario: the plots have hover and zoom, while changing macro shocks is done by running the notebook.

## Assumptions and limitations

- No observed defaults, open-banking transactions, actual macroeconomic data, or representative loan sample. Labels depend on tested synthetic predictors, so performance is not evidence of external predictive validity.
- Portfolio generation does not replicate underwriting acceptance; some simulated borrowers have DBR exceeding 100%. The 50% DBR threshold is illustrative, not a statement of regulation.
- Fixed-rate loans do not reprice during this stylized snapshot. Existing debt and balances are held constant; living expenses, fees, prepayment, and repayment dynamics are excluded.
- Monte Carlo means, volatilities and correlations are assumptions; clipping changes the realized joint distribution. Vulnerability is not default or credit loss.
- The one-period ECL model uses assumed coefficients, haircut, and LGD floor. Its PD is distinct from the synthetic ML default model. It is not a full IFRS 9 model (no staging, lifetime forecasts, discounting, calibrated recoveries, or probability-weighted macro scenarios).
- The same synthetic generator is used for the holdout. Real-data testing, temporal validation, calibration, robustness and fairness assessment are needed prior to practical deployment.

## Development and academic integrity

This is a guided learning project using AI assistance for code generation, debugging and documentation. Mohamed should review and independently verify the calculations, explain the design choices in his own words and ensure an intended recipient accepts AI-assisted work. It must not be represented as independently authored programming or submitted as an unaided coding sample. It is a portfolio demonstration rather than a peer-reviewed research paper or production lending system.

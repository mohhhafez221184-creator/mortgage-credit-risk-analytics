# Mortgage Portfolio Stress Testing and Credit Risk Analytics
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mohhhafez221184-creator/mortgage-credit-risk-analytics/blob/main/Mortgage_Portfolio_Stress_Testing_and_Explainable_AI.ipynb)

**Mohamed Hafez**

## Project Overview

This project explores the impact of changing economic conditions on mortgage portfolio performance, borrower affordability, collateral adequacy and expected credit losses.

Drawing on practical experience in retail credit risk and mortgage assessment, the project combines established credit risk methodologies with statistical modelling, simulation and explainable machine learning techniques.

## Research Objectives

- Assess mortgage portfolio vulnerability under adverse economic conditions.
- Examine the relationship between borrower affordability, collateral values and credit risk.
- Estimate potential credit losses under different macroeconomic scenarios.
- Compare traditional statistical models with machine learning approaches to credit default prediction.
- Investigate the contribution of individual borrower characteristics to predicted credit risk.

## Methodology

The analytical framework consists of:

- Mortgage amortisation and repayment modelling.
- Synthetic portfolio generation covering 10,000 mortgage loans.
- Debt Burden Ratio (DBR) and Loan-to-Value (LTV) analysis.
- Macroeconomic stress testing.
- Correlated Monte Carlo simulation using 2,000 iterations.
- Illustrative Probability of Default (PD), Loss Given Default (LGD), Exposure at Default (EAD) and Expected Credit Loss (ECL) modelling.
- Logistic Regression and Gradient Boosting classification.
- SHAP-based model interpretation.
- Bootstrap confidence intervals and statistical model comparison.
- Interactive portfolio risk visualisation.

## Portfolio Overview

| Metric | Value |
|---|---:|
| Number of simulated loans | 10,000 |
| Total outstanding exposure | AED 9.71 billion |
| Average DBR | 44.23% |
| Average LTV | 73.31% |
| Monte Carlo simulations | 2,000 |

## Stress Testing Results

| Economic Scenario | Expected Credit Loss | ECL Ratio |
|---|---:|---:|
| Baseline | AED 34.35 million | 0.35% |
| Moderate | AED 71.17 million | 0.73% |
| Adverse | AED 207.17 million | 2.13% |
| Severe | AED 797.69 million | 8.21% |

The results illustrate how simultaneous reductions in borrower income and property values, combined with rising interest rates, can significantly increase mortgage portfolio vulnerability under the assumed scenarios.

## Model Performance

| Performance Metric | Logistic Regression | Gradient Boosting |
|---|---:|---:|
| ROC-AUC | 0.8138 | 0.8086 |
| Average Precision | 0.5203 | 0.5101 |
| Brier Score | 0.1055 | 0.1067 |

The bootstrap analysis did not establish a statistically significant difference in discriminatory performance between the two models. This highlights the importance of balancing predictive performance, interpretability and model complexity within credit risk research.

## Model Interpretability

SHAP analysis identifies the Debt Burden Ratio, Loan-to-Value ratio and borrower income as the most influential variables within the synthetic default prediction framework.

The interpretability component illustrates how individual borrower characteristics contribute to model predictions and supports the exploration of transparent credit risk assessment.

## Technical Environment

- Python
- NumPy
- Pandas
- SciPy
- Scikit-learn
- SHAP
- Matplotlib
- Seaborn
- Plotly
- Google Colab

## Repository Structure

| File | Description |
|---|---|
| Jupyter Notebook | Complete analytical workflow |
| dashboard_severe.html | Portfolio stress testing dashboard |
| requirements.txt | Python dependencies |
| validation.json | Technical validation information |
| results/ | Statistical and analytical outputs |

## Reproducing the Analysis

The notebook can be opened in Google Colab or Jupyter Notebook. Running all cells sequentially generates the synthetic portfolio, performs the statistical analysis and reproduces the analytical outputs.

## Research Limitations

This project uses synthetic financial data and illustrative modelling assumptions. The findings demonstrate analytical methodology rather than empirically validated credit risk predictions.

Further research involving observed loan performance, historical macroeconomic information and actual repayment behaviour would be required to assess external validity and practical implementation.

The illustrative expected credit loss model is not a complete IFRS 9 implementation.

## Future Research Directions

- Alternative data and open banking applications.
- Financial inclusion and responsible lending.
- Credit risk model calibration and validation.
- Macroeconomic forecasting and portfolio resilience.
- Transparent and explainable credit decision systems.





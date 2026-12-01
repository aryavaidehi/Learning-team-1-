# Insurance Claim Fraud Analysis

Learning Team 1 · Data Analysis & Modelling (DAM)

This project analyses 100,000 motor insurance claims (January 2021 – January 2026)
to answer one question:

> Which customer characteristics and claim patterns drive higher insurance risk and
> claim amounts, and are premiums high enough to keep each insurance category profitable?

## What's inside

| File | Description |
|------|-------------|
| `Learning_team_1_(DAM).ipynb` | Analysis notebook: cleaning, visualisation, correlation, regression, moderation and PCA |
| `Insurance_Claim_Fraud_Report.pdf` | 11-page written report with findings and recommendations |

## Dataset

`insurance_claim_fraud_dataset_cleaned.csv`: 100,000 claims × 62 variables covering
the customer, policy, incident, vehicle, red-flag indicators, cost breakdown, a fraud
risk score (0–100) and a `fraudulent` label. The file is not included in this
repository, so the notebook shows its outputs but cannot be re-run without it.

## Methods

- Data quality checks and outlier handling (IQR capping)
- Descriptive statistics and visualisation (histograms, Q-Q plot, heatmaps, time series, box and violin plots)
- Correlation, simple and multiple linear regression, and moderation analysis
- Principal Component Analysis (PCA) to build four risk and severity indexes
- Indicative premium-versus-claim-cost comparison

## Key findings

- Claim amounts are strongly right-skewed: the mean is 7,066 and the median 3,585.
- Denial is the most common outcome (36%) and is the same across all incident types.
- Repair cost (r = 0.96) and vehicle age (about −644 per year) drive claim size.
  Customer income has no relationship with it (r = 0.00).
- The fraud risk score explains only 2% of claim amount.
- Premiums cover the typical claim (median payout is 0.39× premium), but the average
  payout is 1.84× premium on a one-year reading. Profitability by policy type is not yet tested.

## Limitations

The data contains only claims, so a true loss ratio can't be calculated. The
`fraudulent` label is not yet modelled. Some denied claims carry non-zero payouts.

## Tech stack

Python · pandas · NumPy · matplotlib · seaborn · statsmodels · scikit-learn

## Team

Vaidehi Arya 
Madhav Arora
Krishna 
Abhishek
Aditi

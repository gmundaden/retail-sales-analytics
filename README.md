# Sales Forecasting and Purchase Prediction

Two business questions for a retail company, answered with Python.

## Results

| Question | Model chosen | Result |
|---|---|---|
| What will sales and profit be for September to December 2026? | Decision tree (sales), linear regression (profit) | About $460k sales and $44k profit |
| Will a website visitor with items in their cart buy? | Logistic regression | 77.4% accuracy (baseline 59.3%), ROC-AUC 0.85 |

**How reliable is the forecast?** Treat it with caution. It is based on only
44 months of data, with test R² of 0.51 for sales and 0.16 for profit. The
sales figure is likely low, with a realistic range of about $460k to $555k.

## Key insights
- Buyers view more pages than non-buyers (median 13 vs 9)
- Purchase rate is 47.5% with a discount and 18.3% without
- Demographics and device barely relate to buying

## Methods
Data cleaning, seasonal decomposition, linear regression, decision tree,
logistic regression, random forest, cross-validation

## Tools
Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn, statsmodels

## How to run
The data files are not included. Place `acme_2023_2024.csv`,
`acme_2025_2026.json` and `ACME_Customers.csv` in the notebook's folder,
then run all cells.

## Authors
University course project by Grace Mundaden and Abiela Sarrieddine.

# Sales_forecasting-analysis
📊 90-day e-commerce sales forecasting using Facebook Prophet — data cleaning, seasonality analysis, and validated time-series models across 3 product categories. 82-88% weekly forecast accuracy.

# Sales Demand Forecasting for E-Commerce Inventory Planning
End-to-end time-series forecasting project that predicts 90-day sales demand 
across three product categories (Clothing, Electronics, Home Goods) for an 
e-commerce business, using 2.3 years of daily sales data.

## Problem
A growing online retailer had daily sales data but no reliable way to plan 
inventory or marketing spend ahead of seasonal demand spikes (e.g. Black 
Friday), leading to stockouts and overstock.

## Approach
- **Data cleaning** — audited raw sales data for missing values, duplicate 
  records, and data-entry errors; corrected them transparently rather than 
  dropping rows
- **Exploratory analysis** — identified category-specific seasonal patterns 
  (e.g. Electronics' sharp holiday spike vs. Home Goods' steady demand)
- **Forecasting** — built per-category time-series models using Facebook 
  Prophet, tuned for multiplicative seasonality
- **Validation** — held out 60 days of historical data spanning a real 
  seasonal peak to test whether the model could predict a spike it never saw
- **Business translation** — converted forecasts into category-specific 
  restocking and budget recommendations

## Results
- 82–88% weekly forecast accuracy across all three categories
- Correctly anticipated the Black Friday demand spike on held-out data
- Delivered alongside a non-technical Excel dashboard for stakeholders who 
  don't use Python

## Tools
Python · Pandas · Prophet · Matplotlib · scikit-learn · Jupyter

*Note: this project uses a synthetic dataset constructed to reflect realistic 
e-commerce seasonality patterns, built as a portfolio demonstration.*

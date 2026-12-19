# E-commerce Funnel and Cart-Recovery Analysis

Analysis of about 2.7 million shopper events from an online store, built to answer one question: **when should an abandoned-cart reminder be sent?**

Along the way it covers where shoppers drop off, how new and returning visitors differ, and how many first-time visitors come back.

## Approach

- Cleaned the data and removed likely bots (top 0.1% most active visitors).
- Built a view → cart → purchase funnel, counting a step only if it followed the previous one.
- Measured weekly cohort retention and conversion by visitor type, hour and weekday.
- Looked at how long eventual buyers took to return after abandoning a cart, and used that to suggest reminder timing.
- Sized the opportunity with low, medium and high scenarios, and worked out the sample needed for an A/B test.
- Exported the results to a Power BI dashboard.

## Data

[RetailRocket dataset on Kaggle](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset), using `events.csv` only. 

## Files

- `funnel_retention_analysis.ipynb`: the full analysis, with results and charts
- `powerbi_data/`: CSV files behind the dashboard
- `dashboard/`: Power BI file and preview
- `reports/business_memo.md`: one-page recommendation

## Limitations

- The data shows where people leave, not why.
- It has no prices, so impact is measured in purchases, not revenue.
- The scenario recovery rates are assumptions, not forecasts.
- It covers one shop over a few months, so results may not generalise.
- An abandoned cart means no purchase of that item within 30 minutes. A different cut-off would change the numbers.

**Tools:** Python (pandas, matplotlib, statsmodels), Power BI

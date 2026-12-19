# E-commerce Shopper Behaviour Analysis

Python and Power BI analysis of 2.75 million shopping events from 1.4 million visitors of an online store. It shows where shoppers drop off, when they are active and how quickly they buy.

![Dashboard](dashboard/dashboard_preview.png)

## Key findings
- **Biggest drop-off:** only 2.45% of visitors who viewed a product added it to their cart.
- **Cart to purchase:** 29.73% of visitors who added to cart went on to buy.
- **Fast decisions:** the median time from cart to purchase is about 6 minutes, and about 90% of purchases happen within an hour.
- **Peak times:** views peak in the evening (16:00–22:00 UTC) and are highest on Tuesdays and lowest on Saturdays.
- **Returning visitors:** only 10.2% of visitors were active on more than one day.

## What I did
- Cleaned the data and converted timestamps into dates, hours and weekdays.
- Built a view → add-to-cart → purchase funnel using unique visitors.
- Compared activity by hour of day and day of week.
- Measured the time between adding an item to the cart and buying it.
- Built a Power BI dashboard from the exported results.

## Data
[RetailRocket dataset on Kaggle](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset), using `events.csv` only. The file is too large to upload here: download it and place it in the project folder.

## Files
- `funnel_retention_analysis.ipynb`: the analysis, with results and charts
- `powerbi_data/`: CSV files used for the dashboard
- `dashboard/`: Power BI file and preview image

## Run it
```bash
pip install -r requirements.txt
jupyter notebook funnel_retention_analysis.ipynb
```

## Limitations
- The data shows what people did, not why.
- There are no prices, so revenue is not analysed.
- The funnel checks whether a step happened, not the order of steps.
- Hours are in UTC, not the shop's local time.
- It covers one shop over a few months.

**Tools:** Python (pandas, matplotlib), Power BI

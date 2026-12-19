# E-commerce Shopper Behaviour Analysis

Analysis of 2.75 million shopping events from 1.4 million visitors of an online store, to understand where shoppers drop off, when they are active and how quickly they buy.

## Key findings
- Only 2.45% of visitors who viewed a product added it to their cart. This is the biggest drop-off.
- 29.73% of visitors who added to cart went on to buy.
- Shoppers who buy decide fast: the median time from cart to purchase is about 6 minutes.
- Views peak in the evening (16:00–22:00 UTC) and are highest on Tuesdays and lowest on Saturdays.
- Only 10.2% of visitors were active on more than one day.

## Questions
1. How many visitors drop off at each step before buying?
2. At what times and on which days are shoppers most active?
3. How long do shoppers take to buy after adding an item to the cart?
4. How many visitors return on more than one day?

## What I did
- Cleaned the data and converted timestamps into dates, hours and weekdays.
- Built a view → add-to-cart → purchase funnel using unique visitors.
- Compared activity by hour of day and day of week.
- Measured the time between adding an item to the cart and buying it.
- Checked how many visitors were active on more than one day.
- Exported the results to CSV files for a Power BI dashboard.

## Data
[RetailRocket dataset on Kaggle](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset), using `events.csv` only. 

## Files
- `funnel_retention_analysis.ipynb`: the analysis, with results and charts
- `powerbi_data/`: CSV files used for the dashboard
- `dashboard/`: Power BI file and screenshot

## Run it
pip install -r requirements.txt
jupyter notebook funnel_retention_analysis.ipynb

## Limitations
- The data shows what people did, not why.
- There are no prices, so revenue is not analysed.
- The funnel checks whether a step happened, not the order of steps.
- Hours are in UTC, not the shop's local time.
- It covers one shop over a few months.

**Tools:** Python (pandas, matplotlib), Power BI

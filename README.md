# Cafe Sales: Data Cleaning and Analysis

Cleaning and analysing a messy 10,000-row cafe sales file with Python (pandas, NumPy, Matplotlib, Seaborn).

## Problem
The raw file had blanks, `ERROR` and `UNKNOWN` values across item, quantity, price, total, payment method, location and date.

## Cleaning
- Converted text to numeric and date types
- Rebuilt missing quantity, price and total using Total = Quantity x Price and each item's fixed price
- Filled item names only where the price matched exactly one item
- Marked missing payment method and location as `Unknown`
- Left unrecoverable values blank (23 totals, 460 dates)

## Findings
- Missing totals fell from 502 to 23; revenue across the 9,977 usable rows is 89,096
- Salad earns the most: 22.7% of revenue from known items
- Coffee sells the most units (3,904) but brings only 9.3% of that revenue
- Monthly revenue is stable (about 6,600 to 7,400), with no strong season
- 31.8% of transactions have no payment method and 39.6% have no location

![Revenue by item](charts/revenue_by_item.png)
![Monthly revenue](charts/monthly_revenue.png)

## Recommendations
- Test a coffee + salad or sandwich combo to raise order value
- Make payment method and location mandatory at billing

## Run
    pip install -r requirements.txt
    jupyter notebook analysis.ipynb

## Data
"Cafe Sales - Dirty Data for Cleaning Training" from Kaggle. It is a practice dataset, not real business data. Check the licence on its Kaggle page.

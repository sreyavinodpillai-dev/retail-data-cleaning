# Cleaning Retail Sales Data with Pandas

This is my third task for the Data Analytics & Business Intelligence program at RabTech Academy. I took a messy retail sales dataset from Kaggle (it's synthetic) and cleaned it up so it's ready for analysis.

## What's in here
- `data_cleaning.ipynb` - my notebook, with each step and its output
- `retail_store_sales.csv` - the original data
- `clean_dataset.csv` - the cleaned version

## What I did
The data had a lot of gaps, but not all of them needed guessing. I worked out the missing prices from the total and quantity, and used the category and price to find the missing item names.

Where the discount information was blank, I marked it "Unknown". I also removed 604 rows that had no quantity or total, since there was no reliable way to fill them in.

After that, I fixed the data types, checked for outliers and added columns for year, month and profit. I kept the 60 high-value orders because they looked like genuine large purchases.

## Before and after
| | Before | After |
|---|---|---|
| Rows | 12,575 | 11,971 |
| Columns | 11 | 17 |
| Missing values | 7,229 | 0 |
| Duplicate rows | 0 | 0 |

## One thing to keep in mind
The dataset doesn't include costs, so I assumed a profit margin for each category. The profit figures are only estimates to practise with, not real results.

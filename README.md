# Comparing product prices

I built a Python prototype to extract product names and prices from Amazon India search results. The saved run returned 24 names and 48 prices.

[View the project on my website](https://www.kshitijdesai.com/projects/price-crawler)

## Approach

I gave AutoScraper a one-kilogram sugar listing priced at ₹44 as an example. It used the page structure to find similar product names and prices.

I paired the two lists by position and saved 24 rows in a pandas DataFrame. With twice as many prices as names, the table needs a check against each product listing before it can support price comparisons.

## Run on Kaggle

Import the notebook into Kaggle. The notebook needs internet access and AutoScraper. Check that the example listing and price still appear on the page before running the extraction. The original example used a price of ₹44.

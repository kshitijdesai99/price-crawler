# Comparing product prices

I built a Python prototype to extract product names and prices from Amazon India search results.

## Approach

I gave AutoScraper a one-kilogram sugar listing priced at ₹44 as an example. It used the page structure to find similar product names and prices.

I paired names and prices by position in a pandas DataFrame. A listing can show both the original and discounted price, so I would check each pair against the listing before comparing prices.

## Run on Kaggle

Import the notebook into Kaggle. The notebook needs internet access and AutoScraper. Check that the example listing and price still appear on the page before running the extraction. The original example used a price of ₹44.

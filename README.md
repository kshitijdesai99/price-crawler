# Comparing product prices

I built a Python prototype that turns Amazon India search results into a table of product names and prices.

[View the notebook](price-crawler.ipynb) · [Open the original on Kaggle](https://www.kaggle.com/code/kshitijdesai/public-price-crawler)

## How it works

I gave AutoScraper a sample listing for a kilogram of sugar and its price. It used the page structure to find similar entries. The notebook pairs names and prices by position, so a layout change can produce incorrect matches.

## Run on Kaggle

Import [the notebook](price-crawler.ipynb) into Kaggle. The notebook needs internet access and AutoScraper. Check that the example listing and price still appear on the page before running the extraction. The original example used a price of ₹44.

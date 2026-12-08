# Bengaluru House Prices: Data Analysis & Preprocessing

A data-cleaning and exploratory analysis project on real Bengaluru housing listings, built with Python, Pandas, NumPy and Matplotlib.

## What I did
- Inspected the raw data: 13,320 listings, missing values, duplicates and inconsistent formats.
- Cleaned the data: dropped the high-missing `society` column, removed duplicates, filled missing values, and converted `size` and `total_sqft` into numeric features.
- Created a `price_per_sqft` feature and removed unrealistic listings and extreme price outliers (final dataset: 9,620 records).
- Analysed prices by bedroom count (BHK), location and area type.
- Visualised price distribution, size vs price, and average price by BHK.

## Key findings
- Average price rises with bedroom count, from about 40 lakhs (1 BHK) to about 206 lakhs (4 BHK).
- Plot Area properties have the highest average price (about 144 lakhs).

## Tools
Python · Pandas · NumPy · Matplotlib.

## Dataset
Bengaluru House Price Data from Kaggle.

## Next steps
Build a regression model to predict house prices from the cleaned data.

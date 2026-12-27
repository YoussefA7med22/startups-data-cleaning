# Startups data cleaning

Cleaning and short analysis of spending and profit data for 50 startups with pandas.

## Tasks covered
1. Remove duplicated rows
2. Handle null values
3. Replace zeros in Marketing Spend and R&D Spend
4. Convert both spend columns to integers
5. Convert Profit from text with `$` to a number
6. Rename columns to lowercase
7. Find the most frequent state
8. Find the three highest values of each spending column
9. Find the five highest profits

## Data
Included as [data/50_Startups_.csv](data/50_Startups_.csv). This copy has problems to clean (duplicate rows, missing values, `$` in Profit) and differs from the public [50 Startups](https://www.kaggle.com/datasets/farhanmd29/50-startups) dataset on Kaggle.

## Run it
```
pip install -r requirements.txt jupyter
jupyter notebook notebooks/startups_cleaning.ipynb
```

## Changes since the original version
- Zeros are replaced with the median of non-zero values.
- The tie between New York and California is reported.
- pandas warnings and unused experiments are removed.

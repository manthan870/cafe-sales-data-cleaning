# Cafe Sales Data Cleaning (Excel)

A practice project: cleaning 10,000 rows of messy cafe sales data using Microsoft Excel.

**Data source:** [Cafe Sales - Dirty Data for Cleaning Training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training) (Kaggle, synthetic data)

## Before and after

**Before**

![Raw data](Before.png)

**After**

![Cleaned data](After.png)

## Problems and results

An "issue" is a blank, `ERROR` or `UNKNOWN` value.

| Column | Issues in raw data | Left unresolved |
|---|---|---|
| Item | 969 | 4 unknown, 475 with a combined label |
| Quantity | 479 | 21 |
| Price Per Unit | 533 | 4 |
| Total Spent | 502 | 23 |
| Payment Method | 3,178 | 3,178 (labelled `UNKNOWN`) |
| Location | 3,961 | 3,961 (labelled `UNKNOWN`) |
| Transaction Date | 460 | 460 (left blank) |

## What I did

- Filled missing prices from the item's fixed menu price, or from Total Spent / Quantity.
- Calculated missing Quantity and Total Spent using Total = Quantity × Price.
- Identified missing items from their price.
- Standardised dates to `YYYY-MM-DD`.
- Checked for duplicates (none found).
- Added two flag columns, `Need Review` and `Has Date`.

## Limitations

- `Cake/Juice` (price 3) and `Sandwich/Smoothie` (price 4) are combined labels. The exact item could not be determined.
- Values that could not be calculated were not guessed.
- 499 rows are flagged `Need Review`: 475 with a combined label and 24 with missing item or number values.

## Files

- `cleaned_cafe_sales.xlsx`: the workbook (raw data, cleaned data, cleaning log and summary)
- `Before.png` and `After.png`: screenshots

## Attribution and license

Original dataset: [Cafe Sales - Dirty Data for Cleaning Training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training) by Ahmed Mohamed, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

The cleaned data in this repository is a modified version (changes are described above) and is shared under the same license.

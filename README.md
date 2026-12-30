# Customer-Segmentation
Customer segmentation using RFM analysis in Python , SQL, NumPy , Pandas . seaborn,matplotlib
# Customer Segmentation using RFM

## Goal
Group a retail shop's customers by buying behaviour and suggest an action for each group.

## Data
Online Retail II (UCI), December 2009 to December 2011.

## Tools
Python, pandas, NumPy, SQL (SQLite), Matplotlib, Seaborn, Excel

## Method
1. Cleaned the data
2. Explored sales using SQL
3. Scored customers on Recency, Frequency and Monetary value
4. Grouped them into five segments using rules

## Results
| Segment | Customers % | Revenue % | Action |
|---|---|---|---|
| Loyal big spenders | 26.7 | 71.5 | Rewards and early access |
| Regulars | 36.1 | 17.6 | Bundle offers |
| Slipping away | 7.6 | 8.1 | Win-back discount |
| Lost | 23.4 | 2.2 | Low-cost email only |
| New or occasional | 6.2 | 0.6 | Welcome offer |

## Limitations
Rows without a customer ID are excluded. Cancelled invoices are removed but not matched to the original sales.

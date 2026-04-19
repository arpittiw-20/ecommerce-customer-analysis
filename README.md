# E-Commerce Customer Analysis

## Overview
End-to-end data analysis project on 500,000+ UK e-commerce transactions.
Customer segmentation using RFM analysis and purchase behavior analysis.

## Tools Used
- Python (Pandas, Matplotlib, Seaborn)
- SQL (SQLite)
- Google Colab
- Power BI Desktop

## Dataset
- Source: UCI Machine Learning Repository
- Rows: 541,909 | Columns: 8
- Period: December 2010 to December 2011

## What I Did
1. Loaded and explored the raw dataset
2. Cleaned data — removed nulls, returns, zero prices
3. Created SQLite database and ran SQL queries
4. Analyzed monthly revenue trends and top products
5. Built RFM model to segment customers
6. Created Power BI dashboard with 6 visuals

## Customer Segments Found
| Segment | Description |
|---|---|
| Champions | Best customers — high recency, frequency, spend |
| Loyal Customers | Regular buyers with consistent spend |
| At Risk | Used to buy but haven't recently |
| Lost | Low scores across all RFM metrics |

## Key Findings
- Champions = 18% of customers but 45% of revenue
- November had the highest revenue (holiday season)
- Top 10 products drove 23% of total sales
- 30% of customers are At Risk — win-back opportunity

## How to Run
1. Open ecommerce_analysis.ipynb in Google Colab
2. Upload Online Retail.xlsx dataset
3. Run all cells from top to bottom
4. Open ecommerce_dashboard.pbix in Power BI Desktop

readme_note = """
## Note on Dataset
The uploaded CSV contains 50,000 rows (sample) to meet GitHub's 25MB file limit.
Full dataset (541,909 rows) is available at:
https://archive.ics.uci.edu/dataset/352/online+retail
Run the notebook from Cell 1 to regenerate the full cleaned dataset.
"""
print(readme_note)

## Dashboard Preview
![Dashboard](dashboard.png)
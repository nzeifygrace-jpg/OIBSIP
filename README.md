# Exploratory Data Analysis on Retail Sales Data

Oasis Infobyte Virtual Internship | Data Analytics | Level 1, Task 1

**Author:** Dr. Ifunanya Grace Nze

## Objective

Explore retail sales data to uncover patterns and customer behavior trends, and recommend business actions.

## Dataset

A bike sales dataset ([sales_data.csv](sales_data.csv)) sourced from Kaggle: 113,036 rows and 18 columns, covering January 2011 to July 2016.

## Tools

Python, pandas, matplotlib, seaborn, Jupyter Notebook (VS Code)

## What the analysis covers

1. Data inspection: shape, data types, null and duplicate checks
2. Descriptive statistics
3. Monthly and quarterly sales trends
4. Customer age and gender distribution
5. Top 10 products by units sold and revenue by category
6. Correlation heatmap
7. Revenue vs profit margin by sub-category
8. Conclusion and recommendations

## Key findings

- Bikes earned about 72% of revenue, but no bike is among the top 10 products by units sold.
- Road Bikes earned the most revenue but had a profit margin of only about 30%.
- Jerseys and Caps had the lowest margins (about 14-15%).
- Customers aged 25-44 made about 62% of transactions.
- December 2015 was the highest revenue month.

## Recommendations

1. Build stock and schedule promotions ahead of December.
2. Test bundles of bikes with higher-margin accessories.
3. Review Jersey and Cap pricing and costs.
4. Focus marketing on customers aged 25-44.
5. Investigate the missing 2014 records before forecasting.

## Data limitations

- No sales are recorded from August to December 2014, and July 2014 has unusually low revenue.
- July 2016 revenue is also unusually low.
- 1,000 exact duplicate rows were retained, as there is no transaction ID to confirm they are errors.
- Age and gender figures count transactions, not unique customers.

## Screenshots

![Sales trends](screenshots/Sales_trend.png)
![Customer demographics](screenshots/Transactions_by_Age_groups_and_Gender.png)
![Products and categories](screenshots/Best_sellers_and_Revenue_generation.png)
![Correlation heatmap](screenshots/Heatmap.jpg)
![Revenue vs profit margin](screenshots/Revenue_vs_Profit_margin.png)

## How to run

```bash
pip install pandas numpy matplotlib seaborn jupyter ipykernel
```

Keep `sales_data.csv` in the same folder as `eda_retail_sales.ipynb`, then run all cells.

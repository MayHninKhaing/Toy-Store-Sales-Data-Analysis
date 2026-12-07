# Toy Store Sales Dashboard

A Power BI dashboard for a chain of toy stores in Mexico. It shows revenue, profit, growth and stock levels, and helps answer: how is the business doing, which stores and products perform best, and what needs restocking.


## Data

Mexico Toy Sales dataset from [Maven Analytics](https://mavenanalytics.io/data-playground/mexico-toy-sales).

It has four CSV files and 18 columns in total. The sales file has 829,262 records covering 2022 and 2023.

| File | Columns |
|---|---|
| sales.csv | Sales_ID, Date, Store_ID, Product_ID, Units |
| stores.csv | Store_ID, Store_Name, Store_City, Store_Location, Store_Open_Date |
| products.csv | Product_ID, Product_Name, Product_Category, Product_Cost, Product_Price |
| inventory.csv | Store_ID, Product_ID, Stock_On_Hand |

## Data preparation

- Combined the four CSV files into one Excel file.
- Checked every column in Power BI and fixed the data types.
- Created a date table with Date, Year, Month Number, Month and Quarter.

## Data model

Four one-to-many relationships:

- Stores to Sales on Store_ID
- Products to Sales on Product_ID
- Stores to Inventory on Store_ID
- Products to Inventory on Product_ID

The date table is used for the time charts.

## Measures

- **Revenue** = units sold × product price
- **Cost** = units sold × product cost
- **Profit** = revenue − cost
- **Profit Margin** = total profit ÷ total revenue
- **Previous Month Sales** = total revenue one month earlier
- **MoM Growth %** = (total revenue − previous month sales) ÷ previous month sales

```
Previous Month Sales =
CALCULATE([Total Revenue], DATEADD('DateTable'[Date], -1, MONTH))

MoM Growth % =
DIVIDE([Total Revenue] - [Previous Month Sales], [Previous Month Sales])
```

Using Quarter instead of Month in the chart gives quarter-over-quarter growth.

## Questions answered

| Question | Visual |
|---|---|
| Total revenue, profit, cost and profit margin | Cards |
| How does revenue change over time? | Line chart, 2022 vs 2023 |
| Are revenue, units sold and profit meeting targets? | KPI gauges |
| Month-over-month growth | Column chart |
| Quarterly growth by store location | Column chart |
| Profit margin by store (top 5) | Area chart |
| How does store location affect sales? | Pie chart |
| Revenue by city | Column chart, highest first |
| Profit margin by product | Treemap |
| Which stores need urgent restocking? | Table of products with low stock |

## Report pages

1. **Dashboard**: all the main visuals on one page, with a fiscal year slicer
2. **Cash Flow**: revenue, profit, cost, KPIs and growth, with year and quarter slicers
3. **Stores and Product Analysis**: store, city, location and product views, with a store location slicer

## Cash Flow Analysis

![Cash Flow](https://github.com/MayHninKhaing/Toy-Store-Sales-Data-Analysis/blob/4548a4dc2fab983af6e42fd6379aba8ed7578a36/Cash%20Flow%20Analysis.png)

## Stores and Product Analysis

![Stores and Product Analysis](https://github.com/MayHninKhaing/Toy-Store-Sales-Data-Analysis/blob/5d78140e3192349f29fdd9b505ba0531cc43f1b8/Store%20and%20Product%20Analysis.png)

## Dashboard

![Dashboard](https://github.com/MayHninKhaing/Toy-Store-Sales-Data-Analysis/blob/main/Toy%20Store%20Dashboard.png)

## How to open it

1. Download `Toy_Store_Sales_Dashboard.pbix`.
2. Open it in Power BI Desktop (free from Microsoft).
3. Use the slicers to filter the pages.

## Tools

Power BI Desktop, DAX, Excel

## Author

May Hnin Khaing
HDip Data Analytics, Dublin Business School


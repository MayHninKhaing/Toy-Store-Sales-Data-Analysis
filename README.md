Toy Store Financial Performance Analysis | Power BI
Project Overview

This project analyzes toy store sales and inventory data using Microsoft Power BI to evaluate financial performance, profitability, revenue trends, and operational efficiency.

The objective is to transform raw business data into meaningful financial insights through interactive dashboards, financial KPIs, and DAX calculations to support data-driven business decisions.

Tools & Technologies
Microsoft Power BI
Power Query
DAX (Data Analysis Expressions)
Financial Analysis & Business Questions

The project addresses 15 business questions across five key areas:

1. Financial Performance Analysis (Q1–Q4)
What is the total revenue generated across all stores and products?
What is the total cost of products sold?
What is the total profit earned?
What is the overall profit margin?

Approach: Created DAX calculated columns for Revenue, Cost, and Profit, along with a dynamic Profit Margin measure.

dax
Profit Margin =
DIVIDE(
    [Total Profit],
    [Total Revenue]
)


Visualization: Financial KPI cards displaying Revenue, Cost, Profit, and Profit Margin.

2. Revenue Trends & Financial KPI Analysis (Q5–Q10)
Analyzed revenue trends between 2022 and 2023.
Evaluated performance against Revenue, Units Sold, and Profit KPI targets.
Calculated Month-over-Month (MoM) revenue growth.
Analyzed Quarter-over-Quarter (QoQ) revenue growth by store location.

DAX – MoM Revenue Growth

dax
Previous Month Sales =
CALCULATE(
    [Total Revenue],
    DATEADD('DateTable'[Date], -1, MONTH)
)

dax
MoM Growth % =
DIVIDE(
    [Total Revenue] - [Previous Month Sales],
    [Previous Month Sales]
)


Visualization: Line charts and KPI visuals.

3. Store Financial Performance (Q11–Q13)
Identified the top five stores by profit margin.
Evaluated revenue performance across store locations.
Compared revenue contributions across cities.

Visualizations: Area chart, pie chart, and column chart.

4. Product Profitability Analysis (Q14)
Compared profit margins across individual products.
Identified the most profitable products.

Visualization: Treemap.

5. Inventory & Working Capital Awareness (Q15)
Identified products requiring urgent restocking.
Applied a Stock on Hand filter of fewer than 10 units.

Visualization: Table highlighting low-stock products.

Dashboard Preview

!Toy Store Financial Dashboard

Key Financial Insights

The analysis provides visibility into:

Revenue, cost, profit, and profit margin.
Monthly and quarterly revenue growth.
Financial KPI performance.
Profitability across stores and products.
Revenue contributions by location.
Inventory items requiring restocking.
Business Recommendations
Monitor profit margins to identify opportunities to improve profitability.
Analyze revenue growth trends to support financial planning.
Investigate underperforming stores and products.
Monitor financial KPIs to evaluate business performance.
Improve inventory planning by identifying low-stock products.
Skills Demonstrated
Financial Performance Analysis
Revenue and Cost Analysis
Profitability Analysis
Financial KPI Monitoring
Month-over-Month and Quarter-over-Quarter Analysis
DAX Calculations
Power Query
Power BI Dashboard Development
Data Visualization
Business Intelligence
Inventory Analysis
Project Files
Power BI Dashboard: Toy_Store_Sales_Analysis.pbix
Dataset: toy_store_sales.csv
Conclusion

This project demonstrates the use of Power BI to evaluate financial performance, analyze revenue and cost trends, monitor profitability, and assess business KPIs.

By combining financial analysis with interactive visualizations, the dashboard provides actionable insights to support business performance monitoring, profitability improvement, and informed financial decision-making.

Author

Your Name

Aspiring Financial Analyst | Power BI | Excel | SQL | Financial Analysis

# Store Sales Dashboard using Power BI
An interactive Power BI dashboard analyzing sales, profit, and delivery performance for a Superstore-style retail dataset (2019–2020), covering ~3,000 orders across the US.

# Dashboard Preview
<img width="1311" height="740" alt="Sales Dashboard" src="https://github.com/user-attachments/assets/967eb483-8e38-4f5a-bb85-bbbff31f4ae5" />

# Overview
This dashboard was built to answer core retail business questions:

- How are sales and profit trending year-over-year?
- Which categories, sub-categories, and regions drive the most revenue?
- How do shipping mode and payment mode affect the sales mix?
- Where geographically is sales and profit concentrated?

# Dataset
<a href="https://github.com/Pawani10/Store-Sales-Dashboard-using-Power-BI/blob/main/SuperStore_Sales_Dataset.csv"> Store Data </a>

# Key Metrics
- **Total Sales:** 1.57M
- **Total Quantity:** 22K
- **Total Profit:** 175.26K
- **Average Delivery Days:** 4

# Key Insights

- **Sales nearly doubled year-over-year:** sales grew from $564.7K in 2019 to $1.00M in 2020, a 77% increase, while profit grew more modestly from $81.8K to $93.4K over the same period.
- **Office Supplies leads in sales, but Technology is more profitable:** Office Supplies generated the highest revenue ($643.7K), but Technology delivered the highest profit ($90.5K) despite lower sales ($470.6K), pointing to stronger margins in Technology.
- **Furniture is the weakest category by profit:** Furniture brought in $451.5K in sales but only $10K in profit, the lowest profit-to-sales ratio of the three categories.
- **Tables are losing money:** the Tables sub-category posted a net loss of –$11.1K, and Supplies (–$1.7K) and Bookcases (–$0.3K) were also unprofitable, despite positive sales in all three. This is worth flagging as a pricing or discounting issue.
- **Standard Class dominates shipping but is the slowest:** it accounts for the largest share of sales ($912.4K) but averages ~5 days for delivery, compared to same-day and first-class options, which explains why the average delivery time sits around 4 days overall.
- **COD is the leading payment mode:** Cash on Delivery drives the most sales ($667.4K), ahead of Online ($554.0K) and Cards ($344.4K), suggesting most customers prefer to pay after receiving goods.
- **Consumer segment is the primary revenue driver:** Consumer accounts for $753.0K in sales, roughly 1.5x Corporate ($509.7K) and 2.5x Home Office ($303.1K).
- **West is the top-performing region:** West leads with $522.4K in sales, followed by East ($450.2K), Central ($341.0K), and South ($252.1K).

# Tools Used
- **Power BI Desktop:** data modeling, DAX measures, dashboard design
- **Power Query:** data cleaning and transformation

# Notes
- Delivery days are calculated as the average difference between Order Date and Ship Date.
- All figures above were independently verified against the raw dataset to confirm they match the dashboard's KPI cards.

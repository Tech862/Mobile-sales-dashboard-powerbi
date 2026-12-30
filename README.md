# Mobile Sales Dashboard | Power BI Project

This Power BI dashboard tracks 3,835 mobile sales transactions from 2021 through 2024. It brings together sales value, units sold, transactions, average price, customer ratings, payment methods, and city-level sales into one view, with year, quarter and month comparisons and a month-to-date (MTD) trend.

**Developer:** Rahul Dandotiya  
**Tools:** Microsoft Power BI, DAX, Power Query, Microsoft Excel

## Project files

<pre>
📂 <strong>Mobile-Sales-Dashboard-PowerBI</strong>
├── 📊 Mobile Sales Dashboard.pbix  <em>(unavailable)</em>
├── 📗 Mobile Sales Data.xlsx       <em>(kept private)</em>
├── 📕 <a href="./Mobile%20Sales%20Project%20Report.pdf">Mobile Sales Project Report.pdf</a>
├── 📄 <a href="./README.md">README.md</a>
└── 📂 <a href="./Screenshots/">Screenshots</a>
    ├── 🖼️ <a href="./Screenshots/Sales_Overview.png">Sales_Overview.png</a>
    ├── 🖼️ <a href="./Screenshots/Year_Comparison.png">Year_Comparison.png</a>
    └── 🖼️ <a href="./Screenshots/MTD_Analysis.png">MTD_Analysis.png</a>
</pre>

## Dashboard Preview

**May Overview**
![May overview of the Mobile Sales Dashboard](Screenshots/Sales_Overview.png)

**August Year Comparison**
![August view comparing sales with the same period last year](Screenshots/Year_Comparison.png)

**July MTD Trend**
![July MTD trend chart](Screenshots/MTD_Analysis.png)

---

## Why I Built It

Sales reports often take too long to answer simple questions. Is this month doing better than last year? Which models bring in the most revenue? How do customers prefer to pay? This dashboard puts those answers on one page, with filters that update every visual at once.

## Key Features

- **KPI cards** for Total_Sales, Total_Quantity, Transactions and Average_Price
- **Period comparison** against the same period last year, by year, quarter and month
- **MTD report** to track progress within a period
- **Slicers** for Mobile Model, Payment Method, Brand and Year, plus month navigation
- **City map** showing where sales happen
- **Ratings breakdown** by rating status (Good, Average, Poor)
- **Payment method split** based on transaction counts
- **Weekday pattern** showing Total_Sales by day name

## Key Metrics

Each month combines transactions across all available years. Sales equal units sold multiplied by unit price, summed across transactions.

| KPI | May view | July view | August view |
|---|---|---|---|
| Total_Sales | 68M | 70M | 62M |
| Total_Quantity | 2K | 2K | 2K |
| Transactions | 325 | 327 | 322 |
| Average_Price | 41.73K | 40.59K | 38.69K |

## Key Findings

- **Samsung and Vivo lead the brand mix.** Samsung has the highest sales in the May view (about 15.3M), and Vivo has the most transactions (71).
- **Payment methods are evenly spread.** Credit Card, Cash, Debit Card and UPI each account for roughly a quarter of transactions, with Credit Card slightly ahead.
- **Customer ratings lean positive.** Good is the dominant rating status.
- **Sales peak early in the week.** In the May view, Tuesday is the strongest day and Thursday the weakest.
- **August is recovering.** Sales fell from about 23.1M in 2022 to about 18.9M in 2023, then rose to about 19.6M in 2024.

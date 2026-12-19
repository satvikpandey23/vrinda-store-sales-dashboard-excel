# Vrinda Store Annual Report 2022: Sales Analysis Dashboard (Excel)

An interactive Excel dashboard that analyzes a full year of online fashion sales for Vrinda Store across seven sales channels and eight product categories, with customers all over India. It answers where the revenue comes from (channel, state, category, gender, age group), how sales moved month by month, and how many orders did not end in a successful delivery.

![Vrinda Store Annual Report 2022 dashboard](images/dashboard.png)

**At a glance:** 31,047 order lines | ₹21.18 million in sales (₹2.12 crore) | 92% of orders delivered | Women generate 64% of sales | Top 5 states bring in 53% of sales

---

## Table of Contents

1. [Business Problem](#business-problem)
2. [Dataset](#dataset)
3. [Tools and Skills Used](#tools-and-skills-used)
4. [Approach](#approach)
5. [Dashboard Components](#dashboard-components)
6. [Key Insights](#key-insights)
7. [Recommendations](#recommendations)
8. [How to Use the Workbook](#how-to-use-the-workbook)
9. [Repository Structure](#repository-structure)
10. [Limitations and Next Steps](#limitations-and-next-steps)
11. [Contact](#contact)

---

## Business Problem

Vrinda Store sells ethnic and western wear through online marketplaces. Management needs a single annual report that makes the following questions easy to answer without opening raw data:

- Which **channels, states and product categories** drive the most sales?
- Who are the customers: how do sales and orders split by **gender and age group**?
- How did **sales and order volume** change over the 12 months?
- What share of orders are **delivered, returned, refunded or cancelled**?

The dashboard is built so that a manager can filter every chart by **month, channel and category** using slicers.

## Dataset

| Item | Details |
|---|---|
| Source | Vrinda Store sales data (add the link or credit to where you downloaded it) |
| Period | January to December 2022 |
| Size | 31,047 rows, 21 columns (28,471 distinct Order IDs, 28,437 distinct customers) |
| Currency / country | All sales in INR, all shipped within India |
| Key fields | Order ID, Gender, Age, Date, Status, Channel, Category, Size, Qty, Amount, ship-city, ship-state |

Two columns, **Age Group** and **Month**, were derived inside the workbook with formulas. A complete column list is in [docs/data_dictionary.md](docs/data_dictionary.md).

## Tools and Skills Used

- **Microsoft Excel**: Tables (Ctrl + T), calculated columns, PivotTables, PivotCharts, Slicers, dashboard layout
- **Functions:** `IF` (nested), `TEXT`
- **Analysis skills:** KPI definition, segmentation (channel, state, category, gender, age), trend analysis, order-status analysis
- **Visualization skills:** combo chart (columns plus line on a secondary axis), pie, bar and clustered column charts, consistent colour theme, interactive filters

## Approach

1. **Loaded the data into an Excel Table.** The raw data sits in the `Vrinda_Store_Data` sheet as `Table1`, so formulas and PivotTables pick up new rows automatically.
2. **Created calculated columns.**
   - `Age Group`: Age of 50 or more is "Senior", 30 to 49 is "Adult", below 30 is "Teenager".
   - `Month`: `=TEXT([@Date],"mmm")` to give Jan, Feb and so on.
3. **Built one PivotTable per chart** on its own sheet (Sales vs Orders, Men vs Women, Order_Status, States, Age and Gender, Channels).
4. **Created a PivotChart from each PivotTable** and formatted titles, labels, colours and number formats (for example 1.80 M).
5. **Assembled the dashboard** on the `Vrinda_Store_Report_2022` sheet and connected **Month, Channel and Category slicers** to the PivotTables so every chart responds to the filters.
6. **Checked the numbers** against the raw data. Monthly sales, state totals, channel counts and order-status shares all reconcile with the charts.

More detail on each sheet, pivot and chart is in [docs/methodology.md](docs/methodology.md).

## Dashboard Components

| Chart | Type | What it shows |
|---|---|---|
| Orders vs Sales | Combo (column + line) | Monthly sales amount (columns) against order count (line) |
| Sales: Men vs Women | Pie | Share of total sales by gender |
| Order Status | Pie | Share of orders that are Delivered, Returned, Refunded or Cancelled |
| Sales: Top 5 States | Bar | The five states with the highest sales |
| Orders: Age vs Gender | Clustered column | Share of orders by age group, split by gender |
| Orders: Channels | Pie | Share of orders by sales channel |
| Slicers | Filters | Month, Channel, Category |

**KPI definitions used**

| KPI | Definition | Value |
|---|---|---|
| Sales | Sum of `Amount` (all order statuses) | ₹21,176,377 |
| Orders | Count of `Order ID` rows (order lines) | 31,047 |
| Average order line value | Sales divided by order lines | ₹682 |
| Delivery rate | Delivered lines divided by all lines | 92.25% |

## Key Insights

All figures below come from the workbook's data.

**Customers**
- **Women drive most of the revenue:** ₹13.56 M (64%) versus ₹7.61 M (36%) from men.
- **Adults aged 30 to 49 are the largest age group** at 50% of orders. Among women, the adult segment alone accounts for 34.6% of all orders.
- Women outnumber men in every age group.

**Channels**
- **Three marketplaces account for about 80% of orders:** Amazon (35%), Myntra (23%) and Flipkart (22%). Ajio, Nalli, Meesho and Others share the remaining 20%.
- Amazon is also the biggest channel by sales at ₹7.52 M.

**Geography**
- **Maharashtra (₹2.99 M), Karnataka (₹2.65 M), Uttar Pradesh (₹2.10 M), Telangana (₹1.71 M) and Tamil Nadu (₹1.68 M)** together contribute about 53% of total sales.

**Products**
- **The "Set" category generates about half of all sales** (₹10.51 M, 49.6%), followed by Kurta (about 23%) and Western Dress (about 15%). Saree, Top, Blouse, Ethnic Dress and Bottom are small.

**Trend**
- Monthly sales peaked in **March (₹1.93 M)** and fell to their lowest in **November (₹1.62 M)**, a drop of about 16%. Order volume followed the same downward pattern, from 2,819 order lines in March to about 2,380 in November and December.

**Fulfilment**
- **92% of order lines were delivered.** About 7.7% were returned (3.4%), cancelled (2.7%) or refunded (1.7%). These non-delivered lines carry ₹1.47 M of order value (about 6.9% of total sales).

## Recommendations

These are suggestions based on the patterns above, not proven causes.

1. **Protect and grow the women's segment.** With 64% of sales, women-focused campaigns and assortment have the biggest upside, especially the 30 to 49 age group.
2. **Reduce dependence on three marketplaces.** Amazon, Myntra and Flipkart supply roughly 80% of orders, so a policy or fee change on any one of them would hit revenue hard. Test growth on Ajio, Meesho and Nalli.
3. **Double down on "Set" products** while testing whether the low-share categories (Saree, Blouse, Bottom, Ethnic Dress) deserve more promotion or a smaller range.
4. **Look into the second-half decline.** Sales fell from March through November. Review whether promotions, stock availability or seasonality explain it before planning next year's calendar.
5. **Cut the 7.7% of order lines that do not complete.** Investigate return and cancellation reasons by channel and category. Even a small improvement recovers meaningful revenue.
6. **Prioritize logistics and marketing in the top states**, and review Delhi and Kerala as the next-largest markets.

## How to Use the Workbook

1. Download `excel/Vrinda_Store_Data_Analysis.xlsx` and open it in desktop Excel (desktop Excel is recommended, since slicers work best there).
2. Go to the **Vrinda_Store_Report_2022** sheet.
3. Use the **Month, Channel and Category slicers** on the left to filter every chart at once. Click the funnel-with-cross icon on a slicer to clear it.
4. To refresh after changing the data, go to **Data → Refresh All**.
5. The supporting PivotTables and charts are on the other sheets, and the raw data is on `Vrinda_Store_Data`.

> The workbook is about 23 MB, which is within GitHub's upload limit. If you cannot download it, the screenshot above shows the full dashboard.

## Repository Structure

```
vrinda-store-sales-analysis-excel/
├── README.md
├── excel/
│   └── Vrinda_Store_Data_Analysis.xlsx   (workbook with raw data, pivots, dashboard)
├── images/
│   └── dashboard.png                      (dashboard screenshot)
└── docs/
    ├── data_dictionary.md                 (every column explained)
    └── methodology.md                     (sheets, pivots, charts, KPIs, data checks)
```

## Limitations and Next Steps

**Limitations**

- **Sales include all order statuses.** The ₹21.18 M figure is gross order value, including cancelled, returned and refunded lines. Delivered lines alone are worth ₹19.71 M.
- **"Orders" means order lines.** The dashboard counts rows (31,047), and some Order IDs appear more than once (28,471 distinct IDs).
- **The "Teenager" label is misleading.** The formula assigns every age below 30 to this group, and the youngest customer in the data is 18, so it really means ages 18 to 29. "Young Adult" would be a more accurate name.
- **Dates cover only the 4th to 6th of each month.** Monthly figures therefore reflect those days, not complete months.
- **No cost or profit data**, so the analysis covers revenue only, not profitability.
- **One year of data**, so year-on-year growth and true seasonality cannot be measured.
- **Minor data quality issues** (see [docs/data_dictionary.md](docs/data_dictionary.md)): inconsistent capitalization and spellings in `ship-state` and `Category`, six rows with an invalid `Size` value, and a `(blank)` slice with a 0% label in the Channels chart.

**Next steps**

- Clean the source data with **Power Query** (standardize state names and category capitalization, fix invalid sizes).
- Rebuild the analysis in **SQL** (window functions for month-on-month growth and category ranking).
- Create a **Power BI** version with drill-through by state and city.
- Add **return and cancellation analysis** by channel and category, plus **repeat-customer analysis** using `Cust ID`.

## Contact

**[Your Name]** | Aspiring Data Analyst
[LinkedIn](https://www.linkedin.com/in/your-profile) | [Email](mailto:your.email@example.com)

If you found this project useful, feel free to star the repository.

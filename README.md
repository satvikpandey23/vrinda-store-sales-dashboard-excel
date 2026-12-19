# Vrinda Store Annual Report 2022: Sales Analysis Dashboard (Excel)

An interactive Excel dashboard that analyzes a full year of online fashion sales for Vrinda Store across seven sales channels and eight product categories, with customers all over India. It answers where the revenue comes from (channel, state, category, gender, age group), how sales moved month by month, and how many orders did not end in a successful delivery.

![Vrinda Store Annual Report 2022 dashboard](<img width="1223" height="738" alt="Screenshot 2026-12-19 151040" src="https://github.com/user-attachments/assets/01395fd0-5267-45ab-8d1f-3862b5518ab5" />
)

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




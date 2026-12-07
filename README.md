# E-Commerce Sales Analysis: DAX Calculations and Power BI Dashboard

**Data Analytics, Module 2 · Power BI Assignment 2 (DAX and Data Visualization)**
Prepared by Hariharakumar S.

---

## 1. Project Overview

This project extends the e-commerce data model from Assignment 1. It adds calculated columns and DAX measures, then presents the results in a two-page Power BI dashboard.

- **Sales Dashboard:** targets, regional sales, order counts, year-to-date sales and a performance matrix.
- **Product Dashboard:** monthly trend, profitability, category performance and sales distribution.

**Data coverage:** April 2018 to March 2019 · 500 orders · 19 states · 3 categories (Clothing, Electronics, Furniture) · 17 sub-categories.

---

## 2. Folder Contents

| File | Description |
|---|---|
| `E-Commerce_Sales_Analysis_Report.pdf` | Interactive 22-page report with screenshots, DAX formulas, insights and takeaways |
| `README.md` | This file |
| `screenshots/` | All 15 original screenshots (listed in section 9) |
| `.pbix` file | Power BI report with the data model, calculated columns, measures and dashboard (add your own file name here) |

---|---|
| `E-Commerce_Sales_Analysis_Report.pdf` | Interactive 19-page report with screenshots, DAX formulas, insights and takeaways |
| `README.md` | This file |
| `.pbix` file | Power BI report with the data model, calculated columns, measures and dashboard (add your own file name here) |

---

## 3. Data Model

| Table | Role |
|---|---|
| List of Orders | Order-level data (Order ID, Order Date, Customer, State, City, Profit) |
| Order Details | Line-level data (Category, Sub-Category, Quantity, Amount, Profit) |
| Sales target | Monthly target by category |
| Date Table | Calendar (January 2018 to December 2019), related one-to-many to List of Orders on order date |
| Order Details Connector | Bridge on Category linking Sales target to Order Details |

**Supporting column:** `Order Month` in List of Orders holds the first day of each order's month and matches the month key in Sales target.

**Note on relationships:** a direct Date Table to Sales target relationship creates a second filter path and deactivates the order-date relationship, so it is not used. The Actual Sales measure uses `TREATAS` instead.

---

## 4. Calculated Columns (Order Details)

```dax
Category Type = 'Order Details'[Category] & " - " & 'Order Details'[Sub-Category]
```

```dax
Revenue per Order = 'Order Details'[Amount] * 'Order Details'[Quantity]
```

```dax
Sales Category =
IF(
    'Order Details'[Amount] > AVERAGE('Order Details'[Amount]),
    "Above Average",
    "Below Average"
)
```

| Column | Purpose | Example |
|---|---|---|
| Category Type | Combines Category and Sub-Category into one label | Clothing - Hankerchief |
| Revenue per Order | Amount multiplied by Quantity | ₹257 × 5 = ₹1,285 (order B-25608) |
| Sales Category | Above Average or Below Average, compared with the average Amount of the whole table | Every line in the screenshot falls below the average |

In a calculated column, `AVERAGE` over the whole column returns the table-wide average, so each row is compared with the same value. A line exactly equal to the average counts as Below Average.

---|---|
| Category Type | Combines Category and Sub-Category into one label |
| Revenue per Order | Amount multiplied by Quantity |
| Sales Category | Labels each line Above Average or Below Average based on Amount |

---

## 5. DAX Measures

```dax
Average Profit in Delhi =
CALCULATE(
    AVERAGE('Orders Data'[Profit]),
    'Orders Data'[City] = "Delhi"
)
```

```dax
Order Count = DISTINCTCOUNT('Orders Data'[Order ID])
```

```dax
YTD Sales =
TOTALYTD(
    SUM('Order Details'[Amount]),
    'Date Table'[Date]
)
```

```dax
Actual Sales =
CALCULATE(
    SUM('Order Details'[Amount]),
    TREATAS(VALUES('Sales target'[Category]), 'Order Details'[Category]),
    TREATAS(VALUES('Sales target'[Month of Order Date]), 'List of Orders'[Order Month])
)
```

```dax
Achievement % = DIVIDE([Actual Sales], SUM('Sales target'[Target]), 0)
```

| Measure | Result |
|---|---|
| Order Count | 500 orders in total |
| Average Profit in Delhi | About ₹43.31 |
| YTD Sales | ₹1,58,800 (January to March 2019) |
| Actual Sales | ₹4,31,502 |
| Achievement % | 98.99% |

---

## 6. Dashboard Visuals

**Sales Dashboard**
1. KPI cards: total actual sales, total target, Delhi profit, achievement %, minimum target by category (multi-row card)
2. Geographic Sales Analysis (map by city)
3. Order Count Analysis by State (funnel)
4. Year-to-Date Sales (gauge)
5. Sales Performance Matrix (target and actual by month and category)

**Product Dashboard**
6. Monthly Sales Trend (line chart)
7. Comparison of Profit and Quantity by Sub-Category (scatter)
8. Max Profit Margin by Sub-Category (donut)
9. Sales Target Achievement by Category (clustered column)
10. Sales Distribution by Sub-Category (treemap)

Both pages share Category and State slicers and navigation buttons.

---

## 7. Key Results

- **Overall:** ₹4,31,502 actual against ₹4,35,900 target, which is 98.99% and a gap of ₹4,398.
- **By category:** Electronics 128.1%, Furniture 95.7%, Clothing 79.9%. Electronics' surplus offsets Clothing's miss.
- **Seasonality:** the peak is January 2019 (₹61,439) and the low is July 2018 (₹12,966). November is a second peak.
- **Targets:** actual sales beat target in 5 of 12 months.
- **Concentration:** Madhya Pradesh and Maharashtra give 38% of orders. Printers, Bookcases and Saree give about 39% of sales.
- **Profit versus volume:** Saree sells the most units with almost no profit. Printers and Bookcases lead on profit. Tables and Electronic Games are loss-making.

---

## 8. Validation Checks

- Category totals: 1,39,054 + 1,65,267 + 1,27,181 = 4,31,502
- Month totals: 2,72,702 (April to December 2018) + 1,58,800 (January to March 2019) = 4,31,502
- Target totals: 3,05,000 + 1,30,900 = 4,35,900
- Sub-category sales add up to the Electronics and Furniture category totals
- Funnel totals 500 orders across 19 states

---

## 9. Screenshots

All screenshots are in the `screenshots/` folder and are embedded in the PDF.

| File | Shows |
|---|---|
| `01_sales_dashboard.png` | Sales Dashboard, full page |
| `02_product_dashboard.png` | Product Dashboard, full page |
| `03_data_model.png` | Data model (relationships) |
| `04_monthly_sales_trend.png` | Monthly Sales Trend (line chart) |
| `05_profit_vs_quantity_scatter.png` | Profit versus quantity by sub-category (scatter) |
| `06_max_profit_margin_donut.png` | Max profit margin by sub-category (donut) |
| `07_target_achievement.png` | Target against actual sales by category (clustered column) |
| `08_sales_distribution_treemap.png` | Sales distribution by sub-category (treemap) |
| `09_geographic_map.png` | Sales by city (map) |
| `10_order_count_funnel.png` | Order count by state (funnel) |
| `11_ytd_gauge.png` | Year-to-date sales (gauge) |
| `12_sales_performance_matrix.png` | Target and actual by month and category (matrix) |
| `13_calc_column_category_type.png` | Category Type formula and column |
| `14_calc_column_revenue_per_order.png` | Revenue per Order formula and column |
| `15_calc_column_sales_category.png` | Sales Category formula and column |

---

## 10. How to Use the PDF

- Click any entry on the contents page, or any numbered visual on the Dashboard Overview or Full View pages, to jump to its explanation.
- Use the Previous, Contents and Next links at the bottom of each page.
- Open the bookmarks panel in your PDF viewer for the full outline.

---

## 11. Notes and Limitations

- **YTD Sales** is a calendar-year figure. With no year selected it shows January to March 2019 only, so compare it with the same-period target (₹1,30,900), not the full-year target.
- **Targets** exist by category and month only, not by state. Actual-versus-target comparisons are most reliable with no State filter applied.
- **Max Profit Margin** shows the best-case margin, not the average.
- **The data spans 12 months**, so seasonal patterns come from a single year.
- **Table names:** the Delhi and Order Count formulas refer to `'Orders Data'`. Confirm this matches the table name in your .pbix file before submitting.

---

## 12. Tools

Power BI Desktop · DAX · Power Query

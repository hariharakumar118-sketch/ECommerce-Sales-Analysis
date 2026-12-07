<div align="center">

# 📊 E-Commerce Sales Analysis
### DAX Calculations and Power BI Dashboard

**🎓 Data Analytics · Module 2 · Power BI Assignment 2**
👤 Prepared by **Hariharakumar S.**

[📄 Open the PDF Report](E-Commerce_Sales_Analysis_Report.pdf) · [🖼️ Browse Screenshots](screenshots/) · [🧮 Jump to DAX](#dax)

</div>

---

## 🧭 Quick Navigation

| | | |
|---|---|---|
| [🎯 1. Overview](#overview) | [📁 2. Folder](#folder) | [🧩 3. Data Model](#model) |
| [🛠️ 4. Calculated Columns](#columns) | [🧮 5. DAX Measures](#dax) | [📈 6. Dashboard Visuals](#visuals) |
| [💡 7. Key Results](#results) | [✅ 8. Validation](#validation) | [🖼️ 9. Screenshots](#screenshots) |
| [📖 10. Using the PDF](#usepdf) | [🧰 11. Tools](#tools) | |

---

<a id="overview"></a>
## 🎯 1. Project Overview

This project extends the e-commerce data model from Assignment 1. It adds calculated columns and DAX measures, then presents the results in a two-page Power BI dashboard.

- 🛒 **Sales Dashboard:** targets, regional sales, order counts, year-to-date sales and a performance matrix.
- 🛍️ **Product Dashboard:** monthly trend, profitability, category performance and sales distribution.

| 📅 Period | 📦 Orders | 🗺️ States | 🏷️ Categories | 🔖 Sub-categories |
|---|---|---|---|---|
| Apr 2018 – Mar 2019 | 500 | 19 | 3 (Clothing, Electronics, Furniture) | 17 |

---

<a id="folder"></a>
## 📁 2. Folder Contents

| File | Description |
|---|---|
| 📄 [`E-Commerce_Sales_Analysis_Report.pdf`](E-Commerce_Sales_Analysis_Report.pdf) | Interactive 22-page report with screenshots, DAX formulas, insights and takeaways |
| 📝 `README.md` | This file |
| 🖼️ [`screenshots/`](screenshots/) | All 15 original screenshots (see [section 9](#screenshots)) |
| 📊 `.pbix` file | Power BI report with the data model, calculated columns, measures and dashboard (add your own file name here) |

---

<a id="model"></a>
## 🧩 3. Data Model

| Table | Role |
|---|---|
| 🧾 List of Orders | Order-level data (Order ID, Order Date, Customer, State, City, Profit) |
| 📦 Order Details | Line-level data (Category, Sub-Category, Quantity, Amount, Profit) |
| 🎯 Sales target | Monthly target by category |
| 📆 Date Table | Calendar (January 2018 to December 2019), related one-to-many to List of Orders on order date |
| 🔗 Order Details Connector | Bridge on Category linking Sales target to Order Details |

**Supporting column:** `Order Month` in List of Orders holds the first day of each order's month and matches the month key in Sales target.

**Relationship note:** a direct Date Table to Sales target relationship creates a second filter path and deactivates the order-date relationship, so it is not used. The Actual Sales measure uses `TREATAS` instead.

<details>
<summary>🖼️ <b>Click to view the data model</b></summary>
<br>
<img src="screenshots/03_data_model.png" width="560" alt="Data model">
</details>

---

<a id="columns"></a>
## 🛠️ 4. Calculated Columns (Order Details)

<details open>
<summary>🏷️ <b>Category Type</b></summary>

```dax
Category Type = 'Order Details'[Category] & " - " & 'Order Details'[Sub-Category]
```
Combines Category and Sub-Category into one label, for example *Clothing - Hankerchief*.

<img src="screenshots/13_calc_column_category_type.png" width="700" alt="Category Type column">
</details>

<details>
<summary>💰 <b>Revenue per Order</b></summary>

```dax
Revenue per Order = 'Order Details'[Amount] * 'Order Details'[Quantity]
```
Amount multiplied by Quantity, for example ₹257 × 5 = ₹1,285 (order B-25608).

<img src="screenshots/14_calc_column_revenue_per_order.png" width="700" alt="Revenue per Order column">
</details>

<details>
<summary>⚖️ <b>Sales Category</b></summary>

```dax
Sales Category =
IF(
    'Order Details'[Amount] > AVERAGE('Order Details'[Amount]),
    "Above Average",
    "Below Average"
)
```
Labels each line Above Average or Below Average against the average Amount of the whole table. A line exactly equal to the average counts as Below Average.

<img src="screenshots/15_calc_column_sales_category.png" width="700" alt="Sales Category column">
</details>

---

<a id="dax"></a>
## 🧮 5. DAX Measures

<details open>
<summary>🏙️ <b>Average Profit in Delhi</b> → about ₹43.31</summary>

```dax
Average Profit in Delhi =
CALCULATE(
    AVERAGE('Orders Data'[Profit]),
    'Orders Data'[City] = "Delhi"
)
```
</details>

<details open>
<summary>🔢 <b>Order Count</b> → 500 orders</summary>

```dax
Order Count = DISTINCTCOUNT('Orders Data'[Order ID])
```
</details>

<details open>
<summary>📆 <b>YTD Sales</b> → ₹1,58,800 (January to March 2019)</summary>

```dax
YTD Sales =
TOTALYTD(
    SUM('Order Details'[Amount]),
    'Date Table'[Date]
)
```
</details>

<details open>
<summary>💵 <b>Actual Sales</b> → ₹4,31,502</summary>

```dax
Actual Sales =
CALCULATE(
    SUM('Order Details'[Amount]),
    TREATAS(VALUES('Sales target'[Category]), 'Order Details'[Category]),
    TREATAS(VALUES('Sales target'[Month of Order Date]), 'List of Orders'[Order Month])
)
```
</details>

<details open>
<summary>🏆 <b>Achievement %</b> → 98.99%</summary>

```dax
Achievement % = DIVIDE([Actual Sales], SUM('Sales target'[Target]), 0)
```
</details>

| Measure | Result |
|---|---|
| 🔢 Order Count | 500 orders in total |
| 🏙️ Average Profit in Delhi | About ₹43.31 |
| 📆 YTD Sales | ₹1,58,800 |
| 💵 Actual Sales | ₹4,31,502 |
| 🏆 Achievement % | 98.99% |

---

<a id="visuals"></a>
## 📈 6. Dashboard Visuals

<details open>
<summary>🛒 <b>Sales Dashboard</b></summary>

1. 💳 KPI cards: total actual sales, total target, Delhi profit, achievement %, minimum target by category (multi-row card)
2. 🗺️ Geographic Sales Analysis (map by city)
3. 🔻 Order Count Analysis by State (funnel)
4. ⏱️ Year-to-Date Sales (gauge)
5. 🧮 Sales Performance Matrix (target and actual by month and category)

<<img width="1327" height="741" alt="Sales Dashboard" src="https://github.com/user-attachments/assets/d9a76cd1-62c5-43b7-b413-7fbaa4f5d644" />
>
</details>

<details open>
<summary>🛍️ <b>Product Dashboard</b></summary>

6. 📉 Monthly Sales Trend (line chart)
7. 🔵 Comparison of Profit and Quantity by Sub-Category (scatter)
8. 🍩 Max Profit Margin by Sub-Category (donut)
9. 📊 Sales Target Achievement by Category (clustered column)
10. 🟦 Sales Distribution by Sub-Category (treemap)

<<img width="1330" height="736" alt="Product Dashboard" src="https://github.com/user-attachments/assets/316db361-77e9-474e-a923-ca8ed5a7bfcb" />
>
</details>

Both pages share Category and State slicers and navigation buttons. 🎛️

---

<a id="results"></a>
## 💡 7. Key Results

- 🎯 **Overall:** ₹4,31,502 actual against ₹4,35,900 target, which is 98.99% and a gap of ₹4,398.
- 🏷️ **By category:** Electronics 128.1% ✅, Furniture 95.7% 🟡, Clothing 79.9% 🔴. Electronics' surplus offsets Clothing's miss.
- 📆 **Seasonality:** the peak is January 2019 (₹61,439) and the low is July 2018 (₹12,966). November is a second peak.
- 📊 **Targets:** actual sales beat target in 5 of 12 months.
- 🗺️ **Concentration:** Madhya Pradesh and Maharashtra give 38% of orders. Printers, Bookcases and Saree give about 39% of sales.
- 💹 **Profit versus volume:** Saree sells the most units with almost no profit. Printers and Bookcases lead on profit. Tables and Electronic Games are loss-making.

---

<a id="validation"></a>
## ✅ 8. Validation Checks

- ✅ Category totals: 1,39,054 + 1,65,267 + 1,27,181 = 4,31,502
- ✅ Month totals: 2,72,702 (April to December 2018) + 1,58,800 (January to March 2019) = 4,31,502
- ✅ Target totals: 3,05,000 + 1,30,900 = 4,35,900
- ✅ Sub-category sales add up to the Electronics and Furniture category totals
- ✅ Funnel totals 500 orders across 19 states

---

<a id="screenshots"></a>
## 🖼️ 9. Screenshots

All screenshots are in the [`screenshots/`](screenshots/) folder and are embedded in the PDF. Click a file name to open it.

| # | File | Shows |
|---|---|---|
| 1 | [`01_sales_dashboard.png`](<img width="1327" height="741" alt="Sales Dashboard" src="https://github.com/user-attachments/assets/20eb085e-bbf2-4d55-b334-0c9e261c482c" />
) | 🛒 Sales Dashboard, full page |
| 2 | [`02_product_dashboard.png`](<img width="1330" height="736" alt="Product Dashboard" src="https://github.com/user-attachments/assets/5f41f8c2-0b9f-44a2-9321-d76bfe225592" />
) | 🛍️ Product Dashboard, full page |
| 3 | [`03_data_model.png`](<img width="850" height="727" alt="Data Model 2" src="https://github.com/user-attachments/assets/3af27149-e2d9-459e-a991-fc9a8898d286" />
) | 🧩 Data model (relationships) |
| 4 | [`04_monthly_sales_trend.png`](
<img width="1597" height="787" alt="Monthly Sales Trend" src="https://github.com/user-attachments/assets/17fd3b31-188a-49ad-827c-9968ecc8df40" />
) | 📉 Monthly Sales Trend (line chart) |
| 5 | [`05_profit_vs_quantity_scatter.png`](<img width="1600" height="787" alt="Comparison of profit and quantity" src="https://github.com/user-attachments/assets/164f648c-5bbb-434a-8d6c-93d9e88a4f60" />
) | 🔵 Profit versus quantity (scatter) |
| 6 | [`06_max_profit_margin_donut.png`](<img width="1597" height="787" alt="Profit Margin" src="https://github.com/user-attachments/assets/37b50c32-962d-4891-8358-90c7c200f13a" />
) | 🍩 Max profit margin (donut) |
| 7 | [`07_target_achievement.png`](<img width="1600" height="787" alt="Sales Target" src="https://github.com/user-attachments/assets/25a749cc-4e31-403f-b4f2-01b680b181be" />
) | 📊 Target against actual (clustered column) |
| 8 | [`08_sales_distribution_treemap.png`](<img width="1601" height="792" alt="Sales Distribution" src="https://github.com/user-attachments/assets/15302716-beb6-4138-98db-863ea1993fc2" />
) | 🟦 Sales distribution (treemap) |
| 9 | [`09_geographic_map.png`](<img width="1590" height="706" alt="Geo-State Sales" src="https://github.com/user-attachments/assets/230bc4bb-ee42-4ed4-8d58-23a1d380365d" />
) | 🗺️ Sales by city (map) |
| 10 | [`10_order_count_funnel.png`](<img width="1601" height="720" alt="Order count by state" src="https://github.com/user-attachments/assets/ba0a3ad1-4137-4585-8354-5b918f4e06cb" />
) | 🔻 Order count by state (funnel) |
| 11 | [`11_ytd_gauge.png`](<img width="1597" height="787" alt="YTD Sales" src="https://github.com/user-attachments/assets/77e0802e-7d08-4ae9-a524-1cce3f91018d" />
) | ⏱️ Year-to-date sales (gauge) |
| 12 | [`12_sales_performance_matrix.png`](<img width="1597" height="712" alt="Sales Performance  Matrix" src="https://github.com/user-attachments/assets/61260313-769b-4d7b-80e0-6a5430fe8d89" />
) | 🧮 Target and actual by month and category (matrix) |
| 13 | [`13_calc_column_category_type.png`](<img width="1365" height="772" alt="Category Type" src="https://github.com/user-attachments/assets/2316534a-d2e2-4f71-9463-637ef7169899" />
) | 🏷️ Category Type column |
| 14 | [`14_calc_column_revenue_per_order.png`](<img width="1572" height="691" alt="Revenue Per Order" src="https://github.com/user-attachments/assets/81b71a71-6d77-428b-8595-9f4efe54e691" />
) | 💰 Revenue per Order column |
| 15 | [`15_calc_column_sales_category.png`](<img width="1547" height="790" alt="Sales Category" src="https://github.com/user-attachments/assets/34a3b2a5-1436-488b-9de9-1b8ab3945454" />
) | ⚖️ Sales Category column |

<details>
<summary>🔍 <b>Click for a quick visual gallery</b></summary>
<br>

| | |
|---|---|
| <img src="screenshots/04_monthly_sales_trend.png" width="380" alt="Monthly trend"> | <img src="screenshots/05_profit_vs_quantity_scatter.png" width="380" alt="Scatter"> |
| <img src="screenshots/06_max_profit_margin_donut.png" width="380" alt="Donut"> | <img src="screenshots/07_target_achievement.png" width="380" alt="Target achievement"> |
| <img src="screenshots/08_sales_distribution_treemap.png" width="380" alt="Treemap"> | <img src="screenshots/09_geographic_map.png" width="380" alt="Map"> |
| <img src="screenshots/10_order_count_funnel.png" width="380" alt="Funnel"> | <img src="screenshots/11_ytd_gauge.png" width="380" alt="YTD gauge"> |

<img src="screenshots/12_sales_performance_matrix.png" width="560" alt="Matrix">
</details>

---

<a id="usepdf"></a>
## 📖 10. How to Use the PDF

- 👆 Click any entry on the contents page, or any numbered badge on the Dashboard Overview or Full View pages, to jump to its explanation.
- ⏮️ ⏭️ Use the **Previous**, **Contents** and **Next** links at the bottom of each page.
- 🔖 Open the bookmarks panel in your PDF viewer for the full outline.

---

<a id="tools"></a>
## 🧰 11. Tools

`Power BI Desktop` · `DAX` · `Power Query`

<div align="right">

[⬆️ Back to top](#-e-commerce-sales-analysis)

</div>

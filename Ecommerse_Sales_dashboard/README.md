# 🛒 E-commerce Sales Dashboard (Power BI)

An interactive Power BI dashboard analyzing e-commerce sales performance — built to track revenue, profit, and customer order patterns across categories, states, and payment modes.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 Overview

This dashboard was built to turn raw e-commerce order data into a decision-ready view of business performance. It answers questions like:
- Which product categories and sub-categories drive the most sales and profit?
- How are orders distributed across states?
- Which payment modes do customers prefer?
- What is the Average Order Value (AOV), and how does it trend over time?

---

## 📊 Dataset

Raw data is included in this repo under `/data`, split across two related tables:

| File | Rows | Fields |
|---|---|---|
| `Orders.csv` | 500 orders | Order ID, Order Date, CustomerName, State, City |
| `Details.csv` | 1,500 line items | Order ID, Amount, Profit, Quantity, Category, Sub-Category, PaymentMode |

- **Time period:** Jan 2018 – Dec 2018
- **Coverage:** E-commerce orders across Indian states/cities (e.g., Uttar Pradesh, Delhi, Maharashtra, Madhya Pradesh)
- **Relationship:** `Orders` and `Details` are linked via `Order ID` — this is what required proper data modeling in Power BI instead of a single flat table
- **AOV** (Average Order Value) is a calculated DAX measure derived from Amount and order count

---

## 📁 Repository Structure

```
├── sales_dashboard.pbix     # Power BI report file
├── README.md                # This file
├── screenshot.png           # Dashboard preview image
├── data/
│   ├── Orders.csv           # Order-level data (500 rows)
│   └── Details.csv          # Line-item data (1,500 rows)
└── assets/
    └── dark-gradient.jpg    # Background image used in the report theme
```

---

## 📷 Dashboard Preview

![Ecommerce Sales Dashboard](screenshot.png)

---

## 🧩 Dashboard Features

- **KPI Cards** — Sum of Amount (438K), Sum of Profit (37K), Sum of Quantity (6K), Sum of AOV (121.014K)
- **Sum of Amount by State** — Bar chart comparing Maharashtra, Madhya Pradesh, Uttar Pradesh, Delhi
- **Sum of Quantity by Category** — Donut chart split across Clothing (63%), Electronics (21%), Furniture (17%)
- **Sum of Amount by CustomerName** — Bar chart of top customers by order value
- **Sum of Quantity by PaymentMode** — Donut chart split across COD (44%), UPI (21%), Debit Card (13%), Credit Card (12%)
- **Profit by Month** — Column chart tracking monthly profit trend, including loss months (May, September, October, December)
- **Sum of Profit by Sub-Category** — Bar chart ranking Printers, Bookcases, Saree, Accessories, Tables
- **Slicers** — Quarter (Qtr 1–Qtr 4) and State filters for interactive drill-down across the whole page

---

## 🛠️ Tools & Skills Used

- **Power BI Desktop** — data modeling, DAX measures, and report design
- **Data Modeling** — relationships between `Orders` and `Details` tables
- **DAX** — calculated measures (e.g., AOV, Profit)
- **Data Visualization** — chart selection and dashboard layout for storytelling
- **UI/UX for dashboards** — dark theme, clean KPI-first layout for quick readability

---

## 📚 What I Learned

- How to structure a data model with multiple related tables (`Orders` ↔ `Details` linked by Order ID) instead of one flat table
- Writing DAX measures to calculate business metrics like Average Order Value
- Choosing the right visual for the right question (e.g., donut for share-of-total, column for trends over time)
- Designing a dashboard that leads with KPIs first, then supports with detail charts
- Using slicers to make a dashboard interactive rather than static
- The importance of a clean visual hierarchy and consistent theme when presenting data to non-technical stakeholders

---

## 🚀 How to Use

1. Download `sales_dashboard.pbix` from this repository
2. Open it in **Power BI Desktop** (free download from Microsoft)
3. Use the slicers on the report page to filter by category, date, or payment mode
4. Hover over visuals for tooltips with exact values

---

## 📬 Contact

Feel free to connect if you have feedback or questions about this project.

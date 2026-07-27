# Dashboard Page Descriptions

This document provides a detailed breakdown of each page in the Power BI report.

---

## 1. Sales Overview

![Sales Overview](../images/01-sales-overview.png)

**Purpose:** Gives a high-level, at-a-glance view of overall sales performance across all countries for the selected fiscal year.

**Filters / Slicers:**
- Fiscal Year
- Country
- Category
- Channel

**Key Metrics (KPI cards):**
- Total Sales
- Orders
- Gross Profit
- Margin
- Average Order Value
- Average Shipping Days

**Visuals:**
- **Sales Trend by Region** — line chart tracking monthly sales across regions (e.g., Australia, Canada, France, Germany, UK), with toggles to view by Region / Category / Business Type and Month / Year.
- **Sales by Subcategory** — donut chart showing the sales split across product subcategories (e.g., Mountain, Road, Touring bikes).
- **Sales Order Details** — a drillable table listing products with order counts, quantities, and total sales, with a running total.
- **Change vs Last Year** — callout card comparing current sales to the prior year, showing both percentage and absolute growth.

**Use case:** This is the landing page for stakeholders who want a quick pulse check on sales health, growth trends, and regional performance before diving into more detailed pages.

---

## 2. Product Profitability

![Product Profitability](../images/02-product-profitability.png)

**Purpose:** Focuses on margin and profitability at the product level, highlighting where the business is losing money.

**Filters / Slicers:**
- Fiscal Year
- Country
- Category
- Channel

**Key Metrics (KPI cards):**
- Products Sold
- Loss-Making Products
- Profit Lost
- Discount off List (average discount applied vs. list price)

**Visuals:**
- **Margin by Channel and Category** — matrix comparing margin percentage between Internet and Reseller channels across product categories (Accessories, Bikes, Clothing, Components).
- **Fulfilment Status** — donut chart showing the proportion of orders Shipped vs. Outstanding.
- **Sales and Profitability by Subcategory** — bubble chart plotting total sales against margin, with bubble size representing units sold, making it easy to spot high-volume/low-margin subcategories.
- **Product Sold Below Cost** — table listing individual products currently selling at a loss, with total sales and margin per item.

**Use case:** Built for merchandising and finance teams to identify underperforming products/categories, unprofitable discounting, and channel-level margin gaps that need corrective action.

---

## 3. Customer Analysis

![Customer Analysis](../images/03-customer-analysis.png)

**Purpose:** Analyzes customer behavior and value concentration, filtered here to the United Kingdom for FY2019.

**Filters / Slicers:**
- Fiscal Year
- Country
- Category
- Customer Value Segment

**Key Metrics (KPI cards):**
- Active Customers
- Repeat Rate
- Repeat Revenue (% of total revenue from repeat customers)
- Average Spend per Customer

**Visuals:**
- **Top 20 Customers by Sales** — ranked table of the highest-spending individual customers (resellers excluded).
- **Repeat Buyers Drive the Business** — comparison table/bar showing Repeat vs. One-time buyers by customer count, revenue, and average spend.
- **Customer Value Concentration** — table segmenting customers into spend bands (e.g., $500–$1K, $1K–$2.5K, $2.5K+) showing what share of customers vs. revenue each band represents.

**Use case:** Supports customer retention and CRM strategy by identifying high-value customers, measuring repeat-purchase behavior, and understanding how concentrated revenue is among top spenders.

---

## Notes on the Data Model

The report appears to be built on a sales dataset resembling the **AdventureWorks** sample schema (products such as Mountain Bikes, Road Bikes, Touring Bikes, Helmets, Jerseys, Vests). If this is not accurate, update this section with the correct source/schema description.

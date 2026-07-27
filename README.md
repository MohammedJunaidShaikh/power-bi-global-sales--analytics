# Sales Performance Power BI Dashboard

An interactive Power BI report analyzing sales, product profitability, and customer behavior, built to give stakeholders a clear, drillable view of business performance across regions, categories, and fiscal years.

> ✏️ Replace this title and description with your own project name and one-paragraph summary once you confirm the dataset source.

## 📊 Overview

This report contains **3 pages**, each focused on a different lens of the business:

| Page | Focus |
|------|-------|
| [Sales Overview](#1-sales-overview) | Company-wide sales KPIs and trends |
| [Product Profitability](#2-product-profitability) | Margin, discounting, and loss-making products |
| [Customer Analysis](#3-customer-analysis) | Customer value, repeat purchases, and concentration |

Full page-by-page breakdowns (metrics, visuals, and intended use) are in [`docs/dashboard-descriptions.md`](docs/dashboard-descriptions.md).

---

## 1. Sales Overview
![Sales Overview](images/01-sales-overview.png)

High-level KPIs (Total Sales, Orders, Gross Profit, Margin, AOV, Avg Shipping Days), a regional sales trend chart, subcategory breakdown, and a drillable order details table with year-over-year comparison.

## 2. Product Profitability
![Product Profitability](images/02-product-profitability.png)

Margin analysis by channel and category, fulfilment status, a sales-vs-profitability bubble chart by subcategory, and a table surfacing products currently selling below cost.

## 3. Customer Analysis
![Customer Analysis](images/03-customer-analysis.png)

Customer KPIs (Active Customers, Repeat Rate, Repeat Revenue, Avg Spend), a top-20 customers leaderboard, repeat vs. one-time buyer comparison, and customer value concentration by spend band.

---

## 🗂️ Repository Structure

```
├── README.md                       # This file
├── PowerBI/
│   └── your-report.pbix            # Main Power BI report (add your file here)
├── data/
│   └── your-source-data.csv        # Source data used by the report (if applicable)
├── images/
│   ├── 01-sales-overview.png
│   ├── 02-product-profitability.png
│   └── 03-customer-analysis.png
└── docs/
    └── dashboard-descriptions.md   # Detailed page-by-page breakdown
```

## 🛠️ Tech Stack / Tools

- **Power BI Desktop** — report authoring
- Data source: *(update — e.g., CSV, Excel, SQL Server, AdventureWorks sample dataset)*

## 🚀 Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Open the `.pbix` file in the `PowerBI/` folder using **Power BI Desktop**.
3. If the report is connected to source files, update the data source path to point to the files in the `data/` folder, then click **Refresh**.

## 📌 Data Sources

*(Fill in details about where the data comes from — e.g., internal exports, a public dataset, or a live database connection. Do not include credentials or connection strings with sensitive info.)*

## 📈 Key Insights

*(Optional — add 2-3 bullet points on the most interesting findings from the analysis once finalized, e.g., "UK repeat customers generate 12% of revenue from just 7% of customers.")*

## 📄 License

*(Add a license if you want others to be able to reuse this — e.g., MIT.)*

---

### Notes on Large Files

Power BI `.pbix` files can be large. If yours exceeds GitHub's 100MB limit, use [Git LFS](https://git-lfs.github.com/):

```bash
git lfs install
git lfs track "*.pbix"
git add .gitattributes
```

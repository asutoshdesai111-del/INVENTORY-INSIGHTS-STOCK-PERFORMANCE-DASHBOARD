# Inventory Insights & Stock Performance Dashboard

## Overview

A Microsoft Power BI dashboard for monitoring inventory availability, stock distribution, inventory value, regional closing stock, and replenishment requirements.

> **Repository:** https://github.com/asutoshdesai111-del/-INVENTORY-INSIGHTS-STOCK-PERFORMANCE-DASHBOARD

## Dashboard Preview

![Inventory Insights & Stock Performance Dashboard](images/inventory-dashboard.png)

## Key Insights

- **500 total parts** and **442 available products** are represented.
- **Closing stock:** 123K units.
- **Product quantity:** 48K units.
- **Inventory value:** approximately ₹4.74 billion.
- **58 items** require reorder.
- Networking and peripherals contribute the largest shares of product quantity, while IT hardware contributes the smallest.
- The **East region** holds the highest closing stock (approximately 35K); the **North region** holds the least (approximately 16K).
- **Software** has the highest inventory value by category, followed by networking and peripherals.
- The inventory register is sorted by closing stock to highlight low-stock products first.
- The monthly closing-stock trend remains relatively stable, generally between 100K and 150K.

## Dashboard Features

- Category, region, date, supplier, and product-name slicers
- KPI cards for parts, availability, inventory value, closing stock, quantity, and reorder requirements
- Product quantity pie chart by category
- Closing-stock bar chart by region
- Inventory-value column chart by category
- Low-closing-stock inventory register
- Reorder-required gauge
- Monthly closing-stock trend

## Business Questions

- What is the overall stock position?
- Which categories hold the most quantity and inventory value?
- Which regions hold the highest and lowest closing stock?
- Which products have low closing stock?
- How many items require reorder?
- How does closing stock change month by month?

## How to Use

1. Open the report in Microsoft Power BI.
2. Apply category, region, date, supplier, or product filters.
3. Review the KPI cards for the selected inventory view.
4. Compare category and regional charts.
5. Use the inventory register to investigate low-stock products.
6. Monitor reorder requirements and monthly stock trends.

## Data Limitation

The supplied IT inventory data contains asset, quantity, value, vendor, state, status, condition, and reporting-date fields. It does not contain all fields shown in the dashboard, including Supplier, Region, Warehouse, Closing Stock, Reorder Level, or Reorder Required. The provided DAX file does not substitute or invent these fields.

## Repository Files

- `Inventory_Dashboard_DAX.dax` — DAX measures and Power BI build guidance
- `README.md` — Dashboard documentation and summarized insights
- `images/inventory-dashboard.png` — Dashboard screenshot

## Author

**Created with:** Microsoft Power BI

**Project:** Inventory Insights & Stock Performance Dashboard

# Inventory Insights & Stock Performance Dashboard

## Overview

The **Inventory Insights & Stock Performance Dashboard** provides a consolidated view of product availability, inventory value, stock distribution, regional closing stock, and replenishment requirements.

It is designed to help inventory and operations teams monitor stock levels, identify categories or regions that may need attention, and review products with comparatively low closing stock.

> **Tool:** Microsoft Power BI  
> **Dashboard type:** Inventory management and stock performance  
> **Data source:** IT inventory dataset used to build the Power BI report

## Dashboard Preview

![Inventory Insights & Stock Performance Dashboard](images/inventory-dashboard.png)

## Dashboard Insights

### Overall Inventory Position

- **500 total parts** are represented in the dashboard.
- **442 products** are marked as available.
- The **total inventory value is approximately ₹4.74 billion**.
- **Closing stock is 123K units**.
- The selected inventory represents **48K product quantity units**.
- **58 items** require reorder.

These KPIs provide an immediate overview of inventory scale, value, stock availability, and replenishment demand.

### Stock Mix by Category

The pie chart shows product quantity distribution across categories:

- **IT Hardware:** approximately 17.3%, or 9K units
- **Software:** approximately 18.4%, or 9K units
- **Storage:** approximately 20.8%, or 10K units
- **Networking:** approximately 21.6%, or 10K units
- **Peripherals:** approximately 21.9%, or 10K units

Networking and peripherals are the largest contributors to recorded product quantity, while IT hardware is the smallest. The mix is relatively balanced, with no category dominating by an extreme margin.

### Closing Stock by Region

Closing stock varies across the displayed regions:

- **East:** approximately 35K
- **South:** approximately 22K
- **West:** approximately 22K
- **North:** approximately 16K

The East region holds the most closing stock, while the North region holds the least. This suggests that stock allocation and replenishment priorities may vary significantly by region.

### Inventory Value by Category

The category value chart highlights inventory value concentration:

- IT Hardware: ₹116.75 million
- Storage: ₹116.64 million
- Software: ₹910.9 million
- Networking: ₹848.77 million
- Peripherals: ₹805.36 million

Software has the highest recorded inventory value, followed by networking and peripherals. These categories may deserve closer attention for budgeting, purchasing, and value-optimization decisions.

### Inventory Register

The register is sorted by closing stock from lowest to highest. It helps identify individual products that may need replenishment.

The sample records include low-closing-stock items such as:

- P1001 — Mouse 29 — IT Hardware — Closing Stock: 56
- P1002 — Router 21 — IT Hardware — Closing Stock: 29
- P1003 — Laptop 23 — IT Hardware — Closing Stock: 42
- P1004 — Keyboard 25 — IT Hardware — Closing Stock: 115

Each row includes product, category, supplier, region, warehouse, quantity, closing stock, reorder status, and inventory value information.

### Reorder Requirements

The reorder gauge shows **58 items** requiring reorder. Inventory teams should investigate the detailed register to identify the specific products, regions, warehouses, suppliers, and reorder levels involved.

### Monthly Closing Stock Trend

The monthly line chart tracks closing stock over time. The series is relatively stable, fluctuating around the 100K–150K range, with the current visible period ending lower than earlier peaks.

The trend can support:

- Seasonal stock planning
- Identification of abnormal stock changes
- Purchasing and replenishment coordination
- Month-over-month operational reviews

## Interactive Filters

The dashboard provides slicers for:

- Category
- Date range
- Region
- Supplier
- Product name

Changing a slicer updates the connected visuals according to the report's visual-interaction and filter settings.

## Dashboard Features

1. KPI cards for overall inventory position
2. Pie chart for stock mix by category
3. Horizontal bar chart for closing stock by region
4. Column chart for inventory value by category
5. Inventory register sorted by lowest closing stock
6. Reorder-required gauge
7. Monthly closing-stock trend line

## How to Use

1. Open the report in Microsoft Power BI.
2. Select filters for category, region, date, supplier, or product.
3. Review KPI values for the filtered selection.
4. Compare category and regional distributions.
5. Use the inventory register to inspect low-stock records.
6. Review the reorder gauge and monthly trend.
7. Reset filters to return to the overall view.

## Business Questions Answered

- How many products are represented in the inventory?
- How many products are available?
- What is the total inventory value?
- How is stock quantity distributed across categories?
- Which regions hold the most or least closing stock?
- Which categories hold the greatest inventory value?
- Which products have low closing stock?
- How many items require reorder?
- How has closing stock changed over time?

## Repository Contents

```text
INVENTORY-INSIGHTS-STOCK-PERFORMANCE-DASHBOARD/
├── images/
│   └── inventory-dashboard.png
├── Inventory_Dashboard_DAX.dax
└── README.md
```

## Data Limitation

The accompanying DAX file is prepared for an IT inventory dataset containing asset records, quantity, value, vendor, state, status, condition, and reporting dates.

The source does not necessarily contain Supplier, Region, Warehouse, Closing Stock, Reorder Level, or a Reorder Required field. Where those fields are missing, the measures do not invent or substitute values.

## Author

**Created with:** Microsoft Power BI  
**Project:** Inventory Insights & Stock Performance Dashboard

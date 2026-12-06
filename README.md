# Inventory Insights & Stock Performance Dashboard

## Overview

The **Inventory Insights & Stock Performance Dashboard** provides a
consolidated view of product availability, inventory value, stock
distribution, regional closing stock, and replenishment requirements.

It is designed to help inventory and operations teams monitor stock
levels, identify categories or regions that may need attention, and
review products with comparatively low closing stock. The dashboard
combines high-level KPI cards with category analysis, regional
comparisons, a detailed inventory register, and a monthly stock trend.

> **Tool:** Microsoft Power BI\
> **Dashboard type:** Inventory management and stock performance\
> **Data source:** Inventory dataset used to build the Power BI report

## Dashboard Preview

![Inventory Insights & Stock Performance Dashboard](images/inventory-dashboard.png)

## Dashboard Features

### 1. Interactive Filters / Slicers

The slicers at the top of the report allow users to filter the dashboard
by:

-   **Category** -- view inventory for a selected product category.
-   **Region** -- focus on a particular business region.
-   **Date Range** -- analyze records within the selected date range.
-   **Supplier** -- review inventory associated with a selected
    supplier.
-   **Product Name** -- focus on an individual product.

When a filter is changed, the connected visuals update to reflect the
selected context, subject to the report's visual interactions and
relationships.

### 2. KPI Cards

The KPI cards provide a quick summary of the current inventory position.

  -----------------------------------------------------------------------
  KPI                                 What it tells the user
  ----------------------------------- -----------------------------------
  **Total Parts**                     The total number of products/parts
                                      represented in the current
                                      selection.

  **Available Products**              The number of products shown as
                                      available in the current selection.

  **Inventory Value (₹)**             The total inventory value
                                      represented by the selected data.

  **Closing Stock**                   The total closing stock quantity.

  **Product Quantity**                The total product quantity
                                      represented in the inventory.

  **Reorder Required**                The number of products/items
                                      identified as requiring
                                      replenishment.
  -----------------------------------------------------------------------

These cards help users understand the overall stock position before
exploring individual categories, regions, or products.

### 3. Stock Mix by Category --- Pie Chart

**Visual:** Pie chart\
**Metric shown:** Sum of Product Quantity\
**Grouping:** Category

This chart shows how the total product quantity is distributed across
inventory categories. Each slice represents a category's share of the
overall quantity.

**Why it is useful:** - Compares the relative stock contribution of each
category. - Highlights categories that account for a larger or smaller
share of inventory. - Helps users understand the composition of stock at
a glance.

### 4. Closing Stock by Region --- Bar Chart

**Visual:** Horizontal bar chart\
**Metric shown:** Sum of Closing Stock\
**Grouping:** Region

This chart compares closing stock across the regions in the dataset. The
bar lengths make it easier to see which regions hold more or less
closing stock.

**Why it is useful:** - Compares stock availability across regions. -
Helps identify regions with comparatively low closing stock. - Supports
regional inventory review and stock allocation discussions.

### 5. Inventory Value by Category --- Column Chart

**Visual:** Column chart\
**Metric shown:** Inventory Value\
**Grouping:** Category

This chart compares the monetary value of inventory held in each product
category.

**Why it is useful:** - Shows which categories contribute most to the
total inventory value. - Helps identify categories with a high value of
stock tied up in inventory. - Supports category-level inventory and
purchasing reviews.

### 6. Inventory Register --- Lowest Closing Stock First

**Visual:** Detailed table\
**Sorting:** Closing Stock, from lowest to highest

The inventory register provides a product-level view for investigating
stock records. It displays fields including:

-   Record ID
-   Product ID
-   Product Name
-   Category
-   Supplier
-   Region
-   Warehouse
-   Product Quantity
-   Closing Stock
-   Reorder Level
-   Stock Status
-   Inventory Value (₹)

The table is arranged to show lower closing-stock records first, making
it easier to locate products that may need attention.

**Why it is useful:** - Identifies products with low closing stock. -
Allows users to compare closing stock with the reorder level. - Provides
supplier, warehouse, region, and category details for follow-up. - Helps
users move from summary-level analysis to individual inventory records.

### 7. Reorder Required --- Gauge

**Visual:** Gauge\
**Metric shown:** Reorder Required

The gauge displays the number of items identified as requiring reorder,
against the scale configured in the report.

**Why it is useful:** - Gives users a quick indication of the current
replenishment requirement. - Makes the reorder count easy to notice. -
Helps inventory teams prioritize a review of items that may need
replenishment.

The gauge is a summary indicator. Users should refer to the inventory
register and the underlying reorder logic to identify the specific
products requiring action.

### 8. Monthly Closing Stock Trend --- Line Chart

**Visual:** Line chart\
**Metric shown:** Sum of Closing Stock\
**Grouping:** Month-Year

This chart tracks closing stock across months. The line makes it
possible to observe how the recorded closing-stock quantity changes over
time.

**Why it is useful:** - Shows monthly movement in closing stock. - Helps
identify periods of increasing or decreasing stock. - Supports trend
monitoring and historical inventory review.

## How to Use the Dashboard

1.  Open the report in Power BI.
2.  Use the slicers at the top to select a category, region, date range,
    supplier, or product.
3.  Review the KPI cards to understand the inventory position for the
    selected filters.
4.  Use the pie chart to compare product quantity across categories.
5.  Use the regional bar chart to compare closing stock between regions.
6.  Review the category value chart to understand where inventory value
    is concentrated.
7.  Check the reorder gauge and the inventory register to investigate
    replenishment needs.
8.  Review the monthly trend to understand changes in closing stock over
    time.
9.  Clear or reset slicers to return to the overall dashboard view.

## Business Questions This Dashboard Helps Answer

-   How many products or parts are represented in the inventory?
-   How many products are currently marked as available?
-   What is the total inventory value?
-   How is product quantity distributed across categories?
-   Which regions have higher or lower closing stock?
-   Which categories hold the greatest inventory value?
-   Which products have the lowest closing stock?
-   Which items are identified as requiring reorder?
-   How has closing stock changed month by month?

## Key Benefits

-   **Inventory visibility:** Brings important inventory measures into
    one report.
-   **Stock monitoring:** Makes category-wise and region-wise stock
    comparisons easier.
-   **Replenishment review:** Highlights reorder requirements and
    low-closing-stock records.
-   **Value analysis:** Helps users understand inventory value by
    category.
-   **Trend analysis:** Provides a monthly view of closing-stock
    movement.
-   **Interactive exploration:** Slicers help users investigate the
    inventory from different perspectives.

## Repository Contents

A project-ready Power BI report is included in this repository:

``` text
Inventory Insights & Stock Performance Dashboard.pbip
Inventory Insights & Stock Performance Dashboard.Report/
Inventory Insights & Stock Performance Dashboard.SemanticModel/
INVENTORY REGISTER    LOWEST CLOSING STOCK FIRST.csv
images/inventory-dashboard.png
```

The semantic model currently references an Excel source file at the
original author's local path. After cloning, update the source in
`Inventory Insights & Stock Performance Dashboard.SemanticModel/definition/tables/Total_InventoryTable.tmdl`
to the location of the included CSV (or an equivalent workbook) before
refreshing the model.

The existing `Inventory_Dashboard_DAX.dax` file contains reference
measures for a separate IT-asset model; it is not used by this report.

## Notes

-   KPI values and chart results depend on the dataset and the filters
    selected in Power BI.
-   The dashboard screenshot represents one view of the report; values
    may change when slicers are applied or the dataset is refreshed.
-   The exact calculation of each metric depends on the measures and
    data model configured in the PBIX file.
-   The reorder gauge indicates the report's reorder count; the
    inventory register should be used to inspect the affected products.

## Author
**Name:** Asutosh Desai
**Created with:** Microsoft Power BI\
**Project:** Inventory Insights & Stock Performance Dashboard

------------------------------------------------------------------------

*This project demonstrates inventory reporting and analysis through KPI
monitoring, category-wise analysis, regional stock comparison, reorder
tracking, and monthly closing-stock trends.*

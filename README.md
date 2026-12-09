# Retail Inventory Analytics | Excel & Power BI

An inventory analytics project built with Excel and Power BI. It tracks stock value, units, supplier performance, and low-stock products.

![Dashboard](Inventory_Dashboard.png)

## Dataset
- 100 products from 5 suppliers, covering 15 product types and 6 categories
- Columns: product, category, supplier, purchase and selling price, quantity, minimum stock, stock value, location, last restock date, and stock status
- Total stock: 6,022 units, worth about 2.30M

## Tools
- Microsoft Excel (PivotTables, formulas, charts)
- Power BI Desktop (visuals, slicers)

## What I Built

**Excel**
- 3 PivotTables: stock value by supplier, products by stock status, and units by product
- A dashboard sheet with KPI formulas (SUM, COUNTA, COUNTIF) and charts linked to the PivotTables

**Power BI**
- KPI cards: Total Stock Value (2.30M), Products (100), Total Units (6,022), Low Stock Items (14)
- Total Stock Value by Supplier (bar chart)
- Total Units by Product Name (bar chart)
- Stock status donut chart (In Stock vs Low Stock)
- Table of low-stock products, sorted by quantity
- Supplier slicer for interactive filtering

## Key Observations
- Tech World has the highest stock value (603K, about 26% of the total), followed by Net Store (511K) and Office Plus (497K).
- 14 of 100 products (14%) are at or below their minimum stock level.
- The most critical items are External Hard Drive (1 unit, minimum 30) and Camera (2 units, minimum 17).
- External Hard Drive has the highest total units (621), followed by Headphones (609) and SSD (561).

## Files
- `Inventory_Dashboard.pbix` - Power BI report
- `Retail_Inventory_Data.xlsx` - data, PivotTables, and Excel dashboard
- `Inventory_Dashboard.png` - dashboard screenshot

## Notes
- This is a personal practice project built on a sample dataset, not data from a real company.
- In this sample data, product categories do not always match the product types (for example, laptops listed under Furniture), so the analysis focuses on suppliers, products, and stock status.

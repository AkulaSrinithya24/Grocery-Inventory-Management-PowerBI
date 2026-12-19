# Grocery Inventory Management and Stock Analysis Dashboard Using Power BI

## Project Overview

This project focuses on analyzing grocery inventory data and developing an interactive dashboard using Microsoft Power BI.

The dashboard helps monitor stock availability, identify products requiring replenishment, analyze inventory value, and understand stock distribution across different product categories and suppliers.

## Objectives

- Monitor total products and available stock.
- Identify products requiring reorder.
- Analyze low-stock and out-of-stock products.
- Calculate total inventory value.
- Compare stock quantities across product categories.
- Analyze reorder quantities by category and supplier.
- Provide detailed product-level inventory information.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset

## Dataset Information

- **Dataset:** Grocery_Inventory_and_Sales_Dataset.csv
- **Source:** Kaggle
- **Records:** 990
- **Columns:** 16

The dataset contains product details, categories, supplier information, stock quantities, reorder levels, sales volume, unit prices, inventory value, and date fields.

## Dashboard Pages

### Page 1: Inventory Management

The first page provides an overall summary of inventory performance.

**KPIs:**
- Total Products: 990
- Products Requiring Reorder: 465
- Total Stock: 55,053
- Out of Stock Products: 0
- Total Inventory Value: 332.65K
- Low Stock Products: 465

**Visualizations:**
- Stock Quantity by Category
- Required Reorder Quantity by Category
- Products Requiring Reorder by Supplier
- Stock Status Distribution
- Monthly Stock Quantity by Received Date
- Inventory Value by Category

### Page 2: Low Stock and Reorder Details

The second page provides a detailed product-level table containing:

- Product Name
- Category
- Reorder Level
- Reorder Quantity
- Supplier Name
- Stock Status
- Stock Quantity

Category and Supplier Name slicers help users filter the inventory records.

## DAX Measures

The project uses DAX measures to calculate important inventory KPIs.

**Total Products**
```dax
Total Products =
DISTINCTCOUNT(Inventory_Data[Product_ID])
```

**Products Requiring Reorder**
```dax
Products Requiring Reorder =
CALCULATE(
    DISTINCTCOUNT(Inventory_Data[Product_ID]),
    Inventory_Data[Reorder_Flag] = "Reorder Required"
)
```

**Total Stock**
```dax
Total Stock =
SUM(Inventory_Data[Stock_Quantity])
```

**Out of Stock Products**
```dax
Out of Stock Products =
COALESCE(
    CALCULATE(
        DISTINCTCOUNT(Inventory_Data[Product_ID]),
        Inventory_Data[Stock_Status] = "Out of Stock"
    ),
    0
)
```

**Total Inventory Value**
```dax
Total Inventory Value =
SUM(Inventory_Data[Inventory_Value])
```

**Low Stock Products**
```dax
Low Stock Products =
CALCULATE(
    DISTINCTCOUNT(Inventory_Data[Product_ID]),
    Inventory_Data[Stock_Status] = "Low Stock"
)
```

## Key Findings

- The dataset contains 990 product records.
- Total stock quantity is 55,053 units.
- 465 products are marked as requiring reorder.
- The dashboard reports zero out-of-stock products.
- Total inventory value is approximately 332.65K.
- Fruits and Vegetables have the highest stock quantity among the displayed categories.

## Conclusion

This project demonstrates how Power BI can transform grocery inventory data into meaningful business insights. The dashboard supports inventory monitoring, stock analysis, and replenishment planning through interactive KPIs, visualizations, and product-level details.


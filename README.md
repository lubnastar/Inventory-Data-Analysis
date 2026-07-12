# Inventory-Data-Analysis

## Project Overview
This project focuses on using descriptive analytics to provide a comprehensive overview of inventory status. The main goal is to monitor stock levels, identify products that require reordering, and visualize crucial inventory insights through interactive charts and key performance indicators (KPIs).

## Table of Contents
1.  [Project Overview](#project-overview)
2.  [Data Source](#data-source)
3.  [Data Cleaning](#data-cleaning)
4.  [Key Questions & Answers](#key-questions--answers)
5.  [Visualizations & Dashboard](#visualizations--dashboard)
6.  [Dependencies](#dependencies)

## Data Source
The analysis uses inventory_updated.xlsx, an industrial synthetic dataset simulating real-world supply chain operations. It includes product details, anonymized supplier info, stock quantities, costs, and reorder points.

## Data Cleaning
The following data cleaning steps were performed:
-   Checked for duplicate rows (none found).
-   Checked for missing values (none found).
-   Formatted text columns (`Product_Name`, `Category`, `Supplier_Name`, `Supplier_Country`, `Warehouse`, `Stock_Status`) by stripping whitespace.
-   Converted numerical columns (`Qty_In_Stock`, `Reorder_Point`, `Qty_On_Order`, `Unit_Cost`, `Unit_Price`, `Inventory_Value`, `Lead_Time_Days`) to numeric types, coercing errors and filling NaNs with 0.
-   Converted date columns (`Last_Restock_Date`, `Next_Restock_Date`) to datetime objects.

## Key Questions & Answers
This analysis answers several basic questions related to inventory management:

*   **How many products are available in the inventory?**
    *   There are **23** unique products available.

*   **What is the total value of the inventory?**
    *   The total value of the inventory is **93,857,586.03**.

*   **What is the total quantity of products in stock?**
    *   The total quantity of products in stock is **121,767**.

*   **Which products have the lowest stock levels?**
    *   The products with the lowest stock include 'Mechanical Keyboard' (0 units - Out of Stock), 'Cut-Resistant Safety Gloves' (2 units), 'Heavy-Duty Stapler' (5 units), and 'Manual Pallet Jack' (5 units), among others.

*   **Which supplier provides the most products?**
    *   **Middle East Trading** provides the most products (100).

*   **What is the average lead time for suppliers?**
    *   The average lead time for suppliers is approximately **25.13 days**, ranging from 3 to 46 days.

*   **Which products need reordering?**
    *   **39** products currently have quantities at or below their reorder points, indicating a need for reordering.

## Visualizations & Dashboard
A dashboard has been created to visualize key inventory metrics:

*   **KPIs**: Total Products, Total Stock, Inventory Value, Total Suppliers.
*   **Products by Category**: A horizontal bar chart showing the distribution of products across different categories.
*   **Inventory Movement & Stock Trends Over Time**: A line plot illustrating how total quantity in stock has changed based on last restock dates.
*   **Top 10 Suppliers by Product Contribution**: A pie chart displaying the share of products provided by the top 10 suppliers.
*   **Top 10 Low Stock Products**: A bar chart highlighting products with the lowest quantities in stock, drawing attention to items needing immediate review.
*   **Top 10 Products by Stock Quantity**: A bar chart showing products with the highest quantities in stock.

## Dependencies
The project relies on the following Python libraries:
-   `pandas`
-   `numpy`
-   `matplotlib.pyplot`
-   `seaborn`
-   `plotly.express`

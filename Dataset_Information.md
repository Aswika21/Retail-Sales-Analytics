# Dataset Information

**Project:** Retail Sales Analytics  
**Tools:** SQL Server and Microsoft Excel  
**File:** `retail_sales_dataset.csv`  
**Source:** Kaggle — [Retail Sales Dataset](https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset)  
**Uploader:** `mohammadtalib786`  
**Licence:** CC0: Public Domain  
**Dataset type:** Synthetic (fictional retail transactions)

## Overview

The synthetic dataset contains retail transactions with customer demographics, product categories, quantities, unit prices and total sales amounts. Each row represents one recorded transaction.

| Metric | Value |
|---|---:|
| Records | 1,000 |
| Unique transactions | 1,000 |
| Unique customers | 1,000 |
| Columns | 9 |
| Product categories | 3 |
| Date range | 2023-01-01 to 2024-01-01 |
| Distinct transaction dates | 345 |
| Total units sold | 2,514 |
| Total sales | 456,000.00 |

## Data dictionary

The names and types below refer to the cleaned SQL table (`dbo.RetailSales`). The imported date column was renamed from `Date` to `Transaction_Date`.

| Column | SQL data type | Description |
|---|---|---|
| Transaction_ID | INT | Unique transaction identifier |
| Transaction_Date | DATE | Date of purchase |
| Customer_ID | NVARCHAR(100) | Customer identifier |
| Gender | NVARCHAR(50) | Recorded customer gender |
| Age | INT | Customer age |
| Product_Category | NVARCHAR(100) | Product category |
| Quantity | INT | Units purchased |
| Price_Per_Unit | DECIMAL(18,2) | Unit selling price |
| Total_Amount | DECIMAL(18,2) | Recorded transaction amount |

## Data distribution

| Category | Transactions |
|---|---:|
| Clothing | 351 |
| Electronics | 342 |
| Beauty | 307 |

- Gender: Female (510), Male (490).
- Age: 18–64 years; average 41.392 years.
- Quantity: 1–4 units per transaction.
- Unit price: 25–500; transaction amount: 25–2,000.

## Data preparation

I imported the CSV into `dbo.RetailSales_Raw`, checked for duplicates, invalid values and calculation differences, and created the typed `dbo.RetailSales` table. All 1,000 records were retained. The clean-table checks returned zero invalid records or missing transaction IDs. Raw and clean sales and quantity totals match. The transaction ID is the primary key.

## Limitations

- Currency is not specified.
- Profit, cost, discount, region and individual product details are unavailable.
- Each customer has only one recorded transaction; repeat purchasing and retention cannot be measured meaningfully.
- The data covers all of 2023 and only 1 January 2024. January 2024 is excluded from full-month growth comparisons.


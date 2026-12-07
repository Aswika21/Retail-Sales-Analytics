# Retail Sales Analytics | SQL Server & Excel

## Overview
I analysed retail sales and customer purchasing patterns using SQL Server and built an interactive Excel dashboard. The project covers data preparation, SQL business analysis, Excel formulas, PivotTables and interactive reporting.

## Dataset
- [Retail Sales Dataset — Kaggle](https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset) by mohammadtalib786
- Synthetic data; 1,000 records, 9 original columns, 1,000 unique customers and transactions
- Date range: 2023-01-01 to 2024-01-01
- License: CC0: Public Domain (as shown on the supplied dataset page)
- Currency: unspecified

## Workflow
CSV → SQL Server raw table (`dbo.RetailSales_Raw`) → cleaned table (`dbo.RetailSales`) → SQL business analysis → reporting view (`dbo.vw_RetailSalesReport`) → Power Query → Excel PivotTables → interactive dashboard.

## Dashboard
![Retail sales dashboard](Dashboard.png)

Six KPI cards, six charts, four slicers (category, year, gender and age group), a date timeline and a category summary. The KPI values are linked to an executive PivotTable through helper cells. All-period baseline:

| KPI | Value |
|---|---:|
| Total sales | 456,000 |
| Transactions | 1,000 |
| Customers | 1,000 |
| Units sold | 2,514 |
| Average transaction value | 456.00 |
| Average selling price | 181.38 |

## Key findings
- Electronics leads sales (156,905); Clothing leads transactions (351).
- May 2023 has the highest full-month sales (53,150); September has the lowest (23,620).
- Customers aged 46–55 contribute the highest total sales (100,690).
- Saturday has the highest recorded weekday sales (78,815).

## Project files
Suggested repository layout (place these files in the repository root, or adjust the links if using folders):
- `01_Project_Requirements.docx` — requirements and scope
- `02_Data_Preparation.docx` — SQL import, profiling and cleaning
- `03_Business_Analysis.docx` — SQL queries and results
- [04_Excel_Dashboard.docx](04_Excel_Dashboard.docx) — Excel implementation
- [05_Business_Insights.docx](05_Business_Insights.docx) — insights and recommendations
- [06_Validation_Report.docx](06_Validation_Report.docx) — reconciliation and filter tests
- `Dataset_Information.md` — dataset information
- `Retail_Sales_Analytics.xlsx` — interactive workbook (add the saved local workbook)
- `Dashboard.png` — dashboard screenshot

## How to use
1. Download the CSV from Kaggle and import into SQL Server using the data preparation steps.
2. Run the SQL business analysis and create the reporting view.
3. Open the Excel workbook. Use slicers and the timeline to explore saved data. To refresh from SQL Server, update the connection to your own server/database and use Data > Refresh All.
4. Compare the results with the validation report. Clear filters to return to the overall view.

## Limitations
January 2024 has only one day of transaction data; it is included in overall totals but should not be compared with full months. No cost, profit, discount or regional fields are available. Each customer has one transaction, so retention and repeat purchasing cannot be measured. The data is synthetic and recommendations are exploratory. The documentation is based on recorded SQL/Excel results and user-reported validation; the workbook was not independently rerun for this documentation.

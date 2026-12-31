# Sales Performance Dashboard (Excel Final Practical Exam)

**File:** `YourName_ExcelDashboard.xlsx`

## Objective
Import, clean, analyse and visualise sales data in an interactive Excel dashboard.

## Dataset
Sample retail sales data generated for practice (2025–2026). It is **not** from Kaggle or the UCI ML Repository.

- Raw: 310 rows, including 10 duplicates and some blank values
- Clean: 300 rows
- Columns: Order ID, Order Date, Region, Category, Product, Quantity, Unit Price, Sales, Profit

## Sheets
| Sheet | Purpose |
|---|---|
| Instructions | How to use the workbook |
| Dashboard | KPIs, filters and charts |
| Raw_Data | Original data |
| Clean_Data | Cleaned data |
| Pivot_Tables | Summaries by Region, Category and Product |
| Formulas | Order lookup and region ratings |
| Cleaning_Log | Before and after checks |

## Work Done
1. **Data cleaning:** removed duplicates, filled blank Region with “Unknown”, recovered blank Quantity as Sales / Unit Price, formatted data types.
2. **Pivot tables:** total Sales and Profit by Region, Category and Product.
3. **Formulas:** VLOOKUP, INDEX-MATCH, nested IF, SUMIFS, COUNTIFS.
4. **Visualisation:** bar, pie and line charts, data bars, conditional formatting.
5. **Dashboard:** Region, Category and Year drop-downs with dynamic named ranges.

## How to Use
1. Open the file in Microsoft Excel.
2. On `Dashboard`, choose values in the yellow cells.
3. On `Formulas`, enter an Order ID in the yellow cell.
4. To update pivot tables, use **Data → Refresh All**.

GLOBAL SUPERSTORE 2016 — EXCEL PROJECT

FILES
- Global_Superstore_Sales_Dashboard.xlsx: completed Excel project workbook.
- README.txt: this guide.
- Source_Dataset.xlsx: original dataset supplied for the task.

WORKBOOK SHEETS
1. Dashboard: KPI cards and charts for category revenue, yearly sales, regional revenue and category revenue share.
2. Start Here: project objective, source notes and instructions.
3. Analysis: Excel formulas (SUM, AVERAGE, COUNT, SUMIFS) and pivot-style summary tables.
4. Orders Data: all 51,290 original order lines plus Order Year and Return Status helper fields.
5. Returns: original returns data.
6. People: original regional manager data.

DATA CLEANING NOTES
- All source order rows are retained.
- No duplicate Row IDs were found.
- Blank Postal Code values are retained rather than guessed or deleted.
- Return Status is added by matching Order ID against the Returns sheet.
- The source dataset has Category and Sub-Category, but no Department column. Category is therefore used as the nearest available department-level grouping; it is clearly disclosed in the workbook.

HOW TO USE
- Open the workbook in Microsoft Excel (desktop recommended).
- If formulas do not immediately show results, choose Formulas > Calculate Now.
- Use the Dashboard for the final presentation.
- To create a native PivotTable for practice: select a cell in Orders Data > Insert > PivotTable > New Worksheet. Example: Rows = Category, Values = Sum of Sales.

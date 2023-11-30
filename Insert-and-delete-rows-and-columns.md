**From version 5 EPPlus can insert and delete rows/columns in a worksheet. Formulas/references in the workbook affected by the change will be adjusted, EPPlus does this for formulas, styles, tables, pivot tables, data validations, filters, conditional formatting, sparklines and drawings.**

### Insert columns
We start by creating a workbook, and add a sheet with some numbers and formulas

```csharp
using var package = new ExcelPackage();
var sheet = package.Workbook.Worksheets.Add("Sheet 1");
// FillNumber will add 1, 2, 3, etc in each cell of the range
sheet.Cells["A1:A5"].FillNumber(x => x.StartValue = 1);
// Add two more columns with shared formula that refers to eachother.
sheet.Cells["B1:B5"].Formula = "A$1:A$5 + 1";
sheet.Cells["C1:C5"].Formula = "B$1:B$5 + 1";
sheet.Cells["A1:C5"].Style.Fill.SetBackground(Color.LightYellow);
```
![InsertCols1](Images/InsertDelete/InsertCols1.png)

Now we can use the `Insert` method to insert a column.
```csharp
sheet.Cells["B1"].Insert(eShiftTypeInsert.EntireColumn);
```
![InsertCols2](Images/InsertDelete/InsertCols2.1.png)

As you can see EPPlus has inserted a new column B and moved the former B and C columns to the right. The formula in cell D1 (that previously referred to column B1) has been shifted so it still refer to its neightboring column. The styling (lightyellow background) has also been extended to the right.

#### Insert multiple columns

```csharp
sheet.Cells["A1:C1"].Insert(eShiftTypeInsert.EntireColumn);
```
![InsertCols1](Images/InsertDelete/InsertCols3.1.png)

### Insert rows
Works as [insert columns](#insert-columns), but you use `eShiftTypeInsert.EntireRow` instead.

```csharp
sheet.Cells["A2"].Insert(eShiftTypeInsert.EntireRow);
```
![InsertCols1](Images/InsertDelete/InsertRows1.png)
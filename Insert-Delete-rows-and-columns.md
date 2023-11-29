**EPPlus can insert new rows/columns in a worksheet - formulas, styling, etc will be shifted.**

### Insert columns
We start by creating a workbook, and add a sheet with some numbers and formulas

```csharp
using var package = new ExcelPackage();
var sheet = package.Workbook.Worksheets.Add("Sheet 1");
// FillNumber will add 1, 2, 3, etc in each cell of the range
sheet.Cells["A1:A5"].FillNumber(x => x.StartValue = 1);
// Add two more columns with shared formula that refers to eachother.
sheet.Cells["B1:B5"].Formula = "A1:A5 + 1";
sheet.Cells["C1:C5"].Formula = "B1:B5 + 1";
sheet.Cells["A1:C5"].Style.Fill.SetBackground(Color.LightYellow);
```
![InsertCols1](Images/InsertDelete/InsertCols1.png)

Now we can use the `Insert` method to insert a column.
```csharp
sheet.Cells["B1"].Insert(eShiftTypeInsert.EntireColumn);
```
![InsertCols2](Images/InsertDelete/InsertCols2.1.png)

As you can see EPPlus has inserted a new column before column B. The formula in cell D1 (that previously referred to column B1) has been shifted so it still refer to its neightboring column. The styling (lightyellow background) has also been extended to the right.

Note that EPPlus always will add the new column to the left of the range, so if you do this:

```csharp
sheet.Cells["A1"].Insert(eShiftTypeInsert.EntireColumn);
```
the result will be this:

![InsertCols1](Images/InsertDelete/InsertCols3.png)

> **This page has moved.** The current version of this page is at **[https://epplussoftware.com/docs/worksheet-and-ranges/range-operations/insert-and-delete-rows-columns-and-ranges/](https://epplussoftware.com/docs/worksheet-and-ranges/range-operations/insert-and-delete-rows-columns-and-ranges/)**. The EPPlus documentation is no longer updated in this wiki; please use [[the EPPlus guides](https://epplussoftware.com/docs/)](https://epplussoftware.com/docs/) and update your bookmarks.

**From version 5 EPPlus can insert and delete rows, columns and ranges in a worksheet. Formulas/references in the workbook affected by the change will be adjusted, EPPlus does this for formulas, styles, tables, pivot tables, data validations, filters, conditional formatting, sparklines and drawings.**

**If you need to refresh the cell values after the insert/delete operation you can call the [`[Calculate()](https://epplussoftware.com/docs/formulas-and-filters/formula-calculation/)`](https://epplussoftware.com/docs/formulas-and-filters/formula-calculation/) method.**

### On this page
- [[Insert entire columns](https://claude.ai/chat/04f2ae7d-512a-4bdc-8296-646ba5d5b0ed#insert-entire-columns)](#insert-entire-columns)
- [[Insert entire rows](https://claude.ai/chat/04f2ae7d-512a-4bdc-8296-646ba5d5b0ed#insert-entire-rows)](#insert-entire-rows)
- [[Delete entire columns](https://claude.ai/chat/04f2ae7d-512a-4bdc-8296-646ba5d5b0ed#delete-entire-columns)](#delete-entire-columns)
- [[Delete entire rows](https://claude.ai/chat/04f2ae7d-512a-4bdc-8296-646ba5d5b0ed#delete-entire-rows)](#delete-entire-rows)
- [[Insert ranges/cells](https://claude.ai/chat/04f2ae7d-512a-4bdc-8296-646ba5d5b0ed#insert-rangescells)](#insert-rangescells)
- [[Delete ranges/cells](https://claude.ai/chat/04f2ae7d-512a-4bdc-8296-646ba5d5b0ed#delete-rangescells)](#delete-rangescells)

### Insert entire columns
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
![[InsertCols1](https://claude.ai/chat/Images/InsertDelete/InsertCols1.png)](Images/InsertDelete/InsertCols1.png)

Now we can use the `Insert` method to insert a column.
```csharp
sheet.Cells["B1"].Insert(eShiftTypeInsert.EntireColumn);
```
![[InsertCols2](https://claude.ai/chat/Images/InsertDelete/InsertCols2.2.png)](Images/InsertDelete/InsertCols2.2.png)

As you can see EPPlus has inserted a new column B and moved the former B and C columns to the right. The formula in cell D1 (that previously referred to column B1) has been shifted so it still refer to its neighboring column. The styling (lightyellow background) has also been extended to the right.

#### Insert multiple columns

```csharp
sheet.Cells["A1:C1"].Insert(eShiftTypeInsert.EntireColumn);
```
![[InsertCols1](https://claude.ai/chat/Images/InsertDelete/InsertCols3.1.png)](Images/InsertDelete/InsertCols3.1.png)

### Insert entire rows
Works as [[insert columns](https://claude.ai/chat/04f2ae7d-512a-4bdc-8296-646ba5d5b0ed#insert-columns)](#insert-columns), but you use `eShiftTypeInsert.EntireRow` instead.

```csharp
sheet.Cells["A2"].Insert(eShiftTypeInsert.EntireRow);
```
![[InsertRows1](https://claude.ai/chat/Images/InsertDelete/InsertRows1.png)](Images/InsertDelete/InsertRows1.png)

### Delete entire columns
This is similar to the example in [[insert columns](https://claude.ai/chat/04f2ae7d-512a-4bdc-8296-646ba5d5b0ed#insert-columns)](#insert-columns), but we add an extra column B that we will delete.
```csharp
using var package = new ExcelPackage();
var sheet = package.Workbook.Worksheets.Add("Sheet 1");
sheet.Cells["A1:A5"].FillNumber(x => x.StartValue = 1);
sheet.Cells["B1:B5"].FillNumber(x => x.StartValue = 1);
sheet.Cells["C1:C5"].Formula = "A$1:A$5 + 1";
sheet.Cells["D1:D5"].Formula = "C$1:C$5 + 1";
sheet.Cells["A1:D5"].Style.Fill.SetBackground(Color.LightYellow);
```
![[DeleteCols1](https://claude.ai/chat/Images/InsertDelete/DeleteCols1.png)](Images/InsertDelete/DeleteCols1.png)

Now let's remove column B.
```csharp
sheet.Cells["B1"].Delete(eShiftTypeDelete.EntireColumn);
```
![[DeleteCols2](https://claude.ai/chat/Images/InsertDelete/DeleteCols2.png)](Images/InsertDelete/DeleteCols2.png)

Column B has now been deleted from the worksheet and the former columns C and D has been moved left. The formulas in column C (previously column D) has been shifted so they still refer to its neighboring column.

### Delete entire rows
Works as [[delete columns](https://claude.ai/chat/04f2ae7d-512a-4bdc-8296-646ba5d5b0ed#delete-columns)](#delete-columns), but you use `eShiftTypeInsert.EntireRow` instead.

![[DeleteRows1](https://claude.ai/chat/Images/InsertDelete/DeleteRows1.png)](Images/InsertDelete/DeleteRows1.png)

```csharp
sheet.Cells["A2"].Delete(eShiftTypeDelete.EntireRow);
```
![[DeleteRows2](https://claude.ai/chat/Images/InsertDelete/DeleteRows2.png)](Images/InsertDelete/DeleteRows2.png)

### Insert ranges/cells
To insert specfic cell/range you use the `Insert` function, but use `eShiftTypeInsert.Down` or `eShiftTypeDelete.Right`

#### Example
```csharp
using var package = new ExcelPackage();
var sheet = package.Workbook.Worksheets.Add("Sheet 1");
sheet.Cells["A1:A5"].FillNumber(x => x.StartValue = 1);
sheet.Cells["B1:B5"].FillNumber(x => x.StartValue = 1);
sheet.Cells["C1:C5"].Formula = "A$1:A$5 + 1";
sheet.Cells["D1:D5"].Formula = "C$1:C$5 + 1";
sheet.Cells["A1:D5"].Style.Fill.SetBackground(Color.LightYellow);
```
![[InsertRange1](https://claude.ai/chat/Images/InsertDelete/InsertRange1.png)](Images/InsertDelete/InsertRange1.png)
```csharp
sheet.Cells["B2:C2"].Insert(eShiftTypeInsert.Down);
```
![[InsertRange2](https://claude.ai/chat/Images/InsertDelete/InsertRange2.png)](Images/InsertDelete/InsertRange2.png)

_Since the two rows affected by the insertion have been shifted a row "down" the formula in C6 now refers to A<span>$</span>1:A<span>$</span>5 via implicit intersection, which generates a #VALUE! error_

### Delete ranges/cells
To delete a specfic cell/range you use the `Delete` function, but use `eShiftTypeDelete.Up` or `eShiftTypeDelete.Left`

#### Example
```csharp
using var package = new ExcelPackage();
var sheet = package.Workbook.Worksheets.Add("Sheet 1");
sheet.Cells["A1:A5"].FillNumber(x => x.StartValue = 1);
sheet.Cells["B1:B5"].FillNumber(x => x.StartValue = 1);
sheet.Cells["C1:C5"].Formula = "A$1:A$5 + 1";
sheet.Cells["D1:D5"].Formula = "C$1:C$5 + 1";
sheet.Cells["A1:D5"].Style.Fill.SetBackground(Color.LightYellow);
```
![[DeleteRange1](https://claude.ai/chat/Images/InsertDelete/DeleteRange1.png)](Images/InsertDelete/DeleteRange1.png)
```csharp
sheet.Cells["B2:C2"].Delete(eShiftTypeDelete.Up);
```
![[DeleteRange2](https://claude.ai/chat/Images/InsertDelete/DeleteRange2.png)](Images/InsertDelete/DeleteRange2.png)

_Since the row affected by the deletion has been shifted a row "up" the formula in D5 now refers to C<span>$</span>1:C<span>$</span>4 via implicit intersection, which generates a #VALUE! error_

## See also
- [[Copy ranges or entire worksheets](https://epplussoftware.com/docs/worksheet-and-ranges/range-operations/copy-ranges-or-entire-worksheets/)](https://epplussoftware.com/docs/worksheet-and-ranges/range-operations/copy-ranges-or-entire-worksheets/)
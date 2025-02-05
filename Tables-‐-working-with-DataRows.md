**The DataRows property of the `ExcelTable` class was introduced in EPPlus 8. This property makes it easier to modify the content of an ExcelTable.**

### Create table and set values
Create an empty table with two columns ("Col1" and "Col2")
```csharp
using var p = new ExcelPackage();
var sheet = p.Workbook.Worksheets.Add("Sheet1");
sheet.Cells["A1"].Value = "Col1";
sheet.Cells["B1"].Value = "Col2";
var tbl = sheet.Tables.Add(sheet.Cells["A1:B2"], "Table1");
```
Excel tables are always created with column names and an empty row. Lets set values on the first row.
```csharp
tbl.DataRows[0].SetValue("Col1", 1)
tbl.DataRows[0].SetValue("Col2", 2);
```
You can also set multiple cell values via the `SetValues` function.
```csharp
tbl.DataRows[0].SetValues(1, 2)
// or
tbl.DataRows[0].SetValues(new int[]{ 1, 2 });
```
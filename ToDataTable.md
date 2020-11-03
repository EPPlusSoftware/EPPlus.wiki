**This method lets you export data from a range or a table into a _System.Data.DataTable_.**

## Default behaviour
You can call this method without arguments, in this case the method will execute with its default behaviour.
```csharp
var dataTable = worksheet.Cells["A1:F2"].ToDataTable();
```
In this case it is assumed that:
* The first row of the range contains the column names, the remaining rows contains data.
* Errors in the cells will be handled as blank values.
* Blank values are not allowed for value types (InvalidOperationException will be called).
* Rows where every cell is empty will be ignored.
* The data type of each _DataColumn_ in the _DataTable_ will be determined by the first non blank cell in the corresponding column in the range.

## ToDataTableOptions
You can control the behaviour of the ToDataTable method by setting values on a _ToDataTableOptions_ instance. This can be done either by using the method signature with an _`Action<ToDataTableOptions>`_ argument:
```csharp
// set the DataTable's Name property to "dt2"
var dt2 = sheet.Cells["A1:F11"].ToDataTable(o => o.DataTableName = "dt2");
```
...or by supplying an instance of the ToDataTableOptions class to the ToDataTable method:
```csharp
var options = ToDataTableOptions.Create();
options.DataTableName = "dt2";
var dt2 = sheet.Cells["A1:F1"].ToDataTable(options);
```
### Properties
Here are the properties you can set on the ToDataTableOptions class:

| Name  | Data type | Default value | Description |
| ------------- | ------------- | ------------- | ------------- |
| FirstRowIsColumnNames  | bool  | true  | Indicates whether the first row of the range are the column names. |
| ColumnNameParsingStrategy  | NameParsingStrategy (enum) | Preserve  | If the _FirstRowIsColumnNames_ is true, this property controls how the column names are parsed. _Preserve_ - Preserve the input string as it is, _SpaceToUnderscore_ - Replaces any spaces with underscores, _RemoveSpace_ - Removes all spaces. |
| SkipNumberOfRowsStart | int| 0 | Number of rows that will be skipped from the start (top) of the range. If _FirstRowIsColumnNames_ is true, this will be applied after the first row (column names) has been read. |
| SkipNumberOfRowsEnd  | int| 0|  Number of rows that will be skipped from the end (bottom) of the range. |
| ExcelErrorParsingStrategy  | ExcelErrorParsingStrategy (enum) | HandleExcelErrorsAsBlankCells  | Sets how Excel error values are handled when detected. _HandleExcelErrorsAsBlankCells_ - Excel Errors in cells will be handled as blank cells, _ThrowException_ - An exception will be thrown when an error occurs in a cell, _IgnoreRowWithErrors_ - If an error is detected, the entire row will be ignored |
| EmptyRowStrategy | EmptyRowStrategy (enum) | Ignore|  Controls how rows where all cells are blank should be handled.  _Ignore_ - Ignore the empty row and continue with next, _StopAtFirst_ - Stop reading data into the DataTable when the first empty row occurs. |
| Mappings | DataColumnMappingCollection  |   | A collection of mappings that overrides the default behavious for a specific column. |
| PredefinedMappingsOnly  | bool  | false| If true all columns that are not present in the Mappings collection will be ignored. |
| ColumnNamePrefix  | string| "column"  | If column names are not read from the first row, column names will be generated using this prefix followed by a number (1..n) |
| DataTableName  | string  | "dataTable1"  | Name of the DataTable |
| DataTableNamespace  | string  |   | Namespace of the DataTable |
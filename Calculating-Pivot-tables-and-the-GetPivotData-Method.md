## Pivot Data Calculation
EPPlus from version 7.2 can calculate pivot tables to extract data from it and also to use the `GetPivotData` function.
### Functions & properties
| Method/Property | Description |
| -------- | ------- |
| ExcelPivotTable.Calculate(refresh) |  Calculates the pivot table.<br/>Parameter 0 - if true the cache will be refreshed before calculating. <br/>If false the existing cache will be used. If no cache exists the cache will be created. |
| ExcelPivotTable.GetPivotData(criteriaList, dataField) | Gets data from the pivot table for a data field. <br/>Parameter 0 is a list criterias for the row/column fields.  <br/>Parameter 1 is the data field. |
| ExcelPivotTable.IsCalculated | Boolean flag indicating if the pivot table is calculated.    |

### Using the GetPivotData function
```c#
     var dataWorksheet = package.Workbook.Worksheets["Data"];
     // Add a pivot table starting from cell A1. Data is located in the existing Data worksheet
     var pt = ws.PivotTables.Add(ws.Cells["A1"], dataWorksheet.Cells["A1:D17"], "PivotTable1");
     // Add one column field and one row field.
     pt.ColumnFields.Add(pt.Fields["Continent"]);
     pt.RowFields.Add(pt.Fields["Country"]);
     // Add a data field on "Sales"
     pt.DataFields.Add(pt.Fields["Sales"]);

     // Calculate the pivot table. 
     // The pivot table will be calculated when calculating the worksheet, if no previous calculation has been made (If the IsCalculated flag is false). 
     // The 'true' in the first parameter causes the pivot cache to be refreshed before calculating.
     // If the source data used by the pivot table contains formulas, those formulas must be calculated before calculating the pivot table. 
     pt.Calculate(true);
     ws.Cells["G5"].Formula = "GETPIVOTDATA(\"Sales\",$A$1,\"Continent\",\"North America\",\"Country\",\"USA\")";    
     ws.Cells["G6"].Formula = "GETPIVOTDATA(\"Sales\",$A$1,\"Continent\",\"Europe\")";
     ws.Cells["G7"].Formula = "GETPIVOTDATA(\"Sales\",$A$1)";
     ws.Cells["G8"].Formula = "GETPIVOTDATA(\"Sales\",$A$1,\"Continent\",\"North America\",\"Country\",\"Sweden\")";
     ws.Cells["G9"].Formula = "GETPIVOTDATA(\"Sales\",$A$1,\"Invalid Field\",\"North America\")";
     
     ws.Calculate();
```
## Supported functionality
### Calculating Data Fields on rows and columns:
Functions:
* Sum
* Count
* Average
* Min
* Max
* Product
* Count Numbers
* StdDev
* StdDevP- 
* Var
* VarP

### Support for Show Value as 
Show Value As:
* % of Grand Total
* % of Column Total
* % of Row Total
* % Of
* % of Parent Row Total
* % of Parent Column Total
* % of Parent Total
*  Difference From
*  % Difference From
*  Running Total in
* % Running Total in
* Rank smallest to largest
* Rank largest to smallest
* Index

### Sorting
* Sorting Ascenting or Descending per field.
### Page fields
 * Filter on a single or multiple items.
### Filters
* Caption filters
* Numeric Filters
* Date & Time Filters
* Value Filters
* Top/bottom filters
* Slicers
### Calculated Fields
* Calculated formulas using formulas supported in EPPlus and valid in a pivot table formula field.
### Current limitations:
* EPPlus will not handle external data sources or OLAP data sources.
* EPPlus will not handle subtotals functions set for a row/column field. The data field function is currently used. 
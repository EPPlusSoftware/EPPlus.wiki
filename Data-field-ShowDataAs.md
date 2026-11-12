> **This page has moved.** The current version of this page is at **[https://epplussoftware.com/docs/tables-and-pivot-tables/pivot-tables/data-field-showdataas/](https://epplussoftware.com/docs/tables-and-pivot-tables/pivot-tables/data-field-showdataas/)**. The EPPlus documentation is no longer updated in this wiki; please use [the EPPlus guides](https://epplussoftware.com/docs/) and update your bookmarks.

**EPPlus from version 5.7 supports setting the ShowDataAs (Show Value As in Excel) property on pivot table data fields. ShowDataAs sets different calculation options on the data field.**

EPPlus supports the follwing options:
* Difference from
* Index
* Percent of value
* Percent difference from a value
* Percent of column total,
* Percent of row total
* Percent of total
* Running total
* Percent of parent row 
* Percent of parent column
* Percent of parent
* Rank ascending
* Rank descending
* Percent of running total

To set the `ShowDataAs.Value` property, use the different methods prefixed _Set_ available on 'ShowDataAs' property:
```C#
//This sets 'Show Value As' for the data field to Percent of column total
var df = pivotTable5.DataFields.Add(pivotTable5.Fields["OrderValue"]);
df.Name = "Order value % of total";
df.ShowDataAs.SetPercentOfColumn();
df.Format = "0.0%;";
```

Some ShowValueAs types requires you to relate to an individual item or the previous or the next item:

```C#
var rowField1 = pivotTable5.RowFields.Add(pivotTable5.Fields["CompanyName"]);

var df3 = pivotTable5.DataFields.Add(pivotTable5.Fields["OrderValue"]);
df3.Name = "Count Difference From Previous";
df3.ShowDataAs.SetDifference(rowField1, ePrevNextPivotItem.Previous);
df3.Function = DataFieldFunctions.Count;
df3.Format = "#,##0";
```
![PivotTableShowAs](Images/PivotTableShowDataAs.png)  

### See also
- [Sample 7.2-C#](<https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/07-Tables pivot tables and slicers/02-Pivot tables/PivotTablesSample.cs>) or [Sample 7.2-VB](<https://github.com/EPPlusSoftware/EPPlus.Samples.VB/blob/master/07-Tables pivot tables and slicers/02-Pivot tables/PivotTablesSample.vb>)
- [Pivot tables](https://epplussoftware.com/docs/tables-and-pivot-tables/pivot-tables/)

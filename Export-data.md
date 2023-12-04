### Export data from a spreadsheet

**From the `Cells` property (`ExcelRange`) you can access these methods to write:**
* [`ToText`](ToText) and `ToTextAsync` - Writes a range to a string in a text file format like csv or tsv.
* [`SaveToText`](SaveToText) and `SaveToTextAsync` - Writes a range to a text file like csv or tsv.
* [`ToDataTable`](ToDataTable) - Exports data from a range to a `System.Data.DataTable`
* [`ToCollection`](ToCollection) - Exports data from a range to an `IEnumerable<T>` where T is a class.
* [`ToJson`](JSON-Export) - Exports data from a range to Json.
* [`CreateHtmlExporter`](HTML-Export) - Exports data from a range to html/css.

* `GetValue<T>` - Gets a value, with the option to specify a datatype
* `Value` - Gets or sets the value of the range.

### See also
- [Sample 2 - C#](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/tree/master/02-Import%20and%20export) or [Sample 2 - VB](https://github.com/EPPlusSoftware/EPPlus.Samples.VB/tree/master/02-Import%20and%20export).
- [Import/Export data overview](Reading-and-Writing-Data)
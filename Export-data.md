> **This page has moved.** The current version of this page is at [**https://epplussoftware.com/docs/import-export-data/export/**](https://epplussoftware.com/docs/import-export-data/export/). The EPPlus documentation is no longer updated in this wiki; please use [the EPPlus guides](https://epplussoftware.com/docs/) and update your bookmarks.

### Export data from a spreadsheet

**From the `Cells` property (`ExcelRange`) you can access these methods to write:**

* [`ToText`](https://epplussoftware.com/docs/import-export-data/export/totext/) and `ToTextAsync` - Writes a range to a string in a text file format like csv or tsv.

* [`SaveToText`](https://epplussoftware.com/docs/import-export-data/export/savetotext/) and `SaveToTextAsync` - Writes a range to a text file like csv or tsv.

* [`ToDataTable`](https://epplussoftware.com/docs/import-export-data/export/todatatable/) - Exports data from a range to a `System.Data.DataTable`.

* [`ToCollection`](https://epplussoftware.com/docs/import-export-data/export/tocollection/) - Exports data from a range to an `IEnumerable<T>` where T is a class.

* [`ToJson`](https://epplussoftware.com/docs/import-export-data/export/json-export/) - Exports data from a range to JSON.

* [`CreateHtmlExporter`](https://epplussoftware.com/docs/import-export-data/export/html-export/) - Exports data from a range to HTML/CSS.

* `GetValue<T>` - Gets a value, with the option to specify a datatype.

* `Value` - Gets or sets the value of the range.

### See also

* [Sample 2 - C#](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/tree/master/02-Import%20and%20export) or [Sample 2 - VB](https://github.com/EPPlusSoftware/EPPlus.Samples.VB/tree/master/02-Import%20and%20export)

* [Import/Export data overview](https://epplussoftware.com/docs/import-export-data/)
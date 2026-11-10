> **This page has moved.** The current version of this page is at **[https://epplussoftware.com/docs/import-export-data/](https://epplussoftware.com/docs/import-export-data/)**. The EPPlus documentation is no longer updated in this wiki; please use [the EPPlus guides](https://epplussoftware.com/docs/) and update your bookmarks.

You can read and write data from and to your spreadsheet in a few different ways. The most obvious is to use the `Cells` property of the `ExcelWorksheet` class, shown on the [Getting Started page](https://epplussoftware.com/docs/getting-started/). There are also a few other ways to import/export/read data from/into spreadsheets with EPPlus.

### Load data into a spreadsheet

**From the `Cells` property (ExcelRange) you can access these methods to load data from various sources:**
* [`LoadFromText`](https://epplussoftware.com/docs/import-export-data/import/loadfromtext/) and [`LoadFromTextAsync`](https://epplussoftware.com/docs/import-export-data/import/loadfromtext/)- Read a text file (csv, tsv, etc) and load the data into a range on a worksheet.
* [`LoadFromDataReader`](https://epplussoftware.com/docs/import-export-data/import/loadfromdatareader/) and [`LoadFromDataReaderAsync`](https://epplussoftware.com/docs/import-export-data/import/loadfromdatareader/) - Loads data into a range from an `IDataReader`
* [`LoadFromDataTable`](https://epplussoftware.com/docs/import-export-data/import/loadfromdatatable/) - Loads data into a range from a `System.Data.DataTable`. Can be used for importing data from a range of sources, like XML (example provided) and databases.
* [`LoadFromCollection`](https://epplussoftware.com/docs/import-export-data/import/loadfromcollection/) - Loads data into a range from an `IEnumerable<T>` using reflection.
* [`LoadFromCollection using attributes`](https://epplussoftware.com/docs/import-export-data/import/loadfromcollection-using-attributes/) - Loads data into a range/table from an `IEnumerable<T>` using reflection. Uses attributes that specifies styling, number formats, formulas, etc.
* [`LoadFromDictionaries`](https://epplussoftware.com/docs/import-export-data/import/loadfromdictionaries/) - Loads data into a range from an `IEnumerable` of `ExpandoObject`/`dynamic` objects (via their `IDictionary<string, object>` interface. Useful for importing json data, example provided.
* [`LoadFromArrays`](https://epplussoftware.com/docs/import-export-data/import/loadfromarrays/) - Loads data into a range from an `IEnumerable` of `object[]` where each object array becomes a row in the worksheet.

You can optionally specify a parameter to create an `ExcelTable` when you use these methods. For more detailed examples, have a look at sample 4 & 5 the sample project [Sample-.NET Framework](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp) or [Sample-.NET Framework](https://github.com/EPPlusSoftware/EPPlus.Samples.VB).

### Export data from a spreadsheet

**From the `Cells` property (ExcelRange) you can access these methods to write:**
* [`ToText`](https://epplussoftware.com/docs/import-export-data/export/totext/) and `ToTextAsync` - Writes a range to a csv string.
* [`SaveToText`](https://epplussoftware.com/docs/import-export-data/export/savetotext/) and `SaveToTextAsync` - Writes a range to a csv file.
* [`ToDataTable`](https://epplussoftware.com/docs/import-export-data/export/todatatable/) - Exports data from a range to a `System.Data.DataTable`
* [`ToCollection`](https://epplussoftware.com/docs/import-export-data/export/tocollection/) - Exports data from a range to an `IEnumerable<T>` where T is a class.
* [`ToJson`](https://epplussoftware.com/docs/import-export-data/export/json-export/) - Exports data from a range to Json.
* [`CreateHtmlExporter`](https://epplussoftware.com/docs/output-formats/html/) - Exports data from a range to html/css.
* `GetValue<T>` - Gets a value, with the option to specify a datatype
* `Value` - Gets or sets the value of the range.

**You can also use the `GetValue` and `SetValue` methods directly on the worksheet object.
(This will give a little bit better performance than reading/writing via the range):**
* `GetValue<T>` - Gets a value of a single cell, with the option to specify a datatype
* `SetValue` - Sets a value of a single cell

**Since the Cells property implements the `IEnumerable` interface, you can use Linq to query data from a worksheet.**

```csharp
var query1= (from cell in sheet.Cells["d:d"] where cell.Value is double && (double)cell.Value >= 9990 && (double)cell.Value <= 10000 select cell);
```

Most of these methods are demonstrated in the [sample project](https://epplussoftware.com/docs/getting-started/the-sample-project/).

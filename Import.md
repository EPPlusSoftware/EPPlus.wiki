> **This page has moved.** The current version of this page is at [**https://epplussoftware.com/docs/import-export-data/import/**](https://epplussoftware.com/docs/import-export-data/import/). The EPPlus documentation is no longer updated in this wiki; please use [the EPPlus guides](https://epplussoftware.com/docs/) and update your bookmarks.

### Load data into a spreadsheet

**From the `Cells` property (`ExcelRange`) you can access these methods to load data from various sources:**

* [`LoadFromText`](https://epplussoftware.com/docs/import-export-data/import/loadfromtext/) and [`LoadFromTextAsync`](https://epplussoftware.com/docs/import-export-data/import/loadfromtextasync/) - Read a text file (csv, tsv, etc) and load the data into a range on a worksheet.

* [`LoadFromDataReader`](https://epplussoftware.com/docs/import-export-data/import/loadfromdatareader/) and [`LoadFromDataReaderAsync`](https://epplussoftware.com/docs/import-export-data/import/loadfromdatareaderasync/) - Loads data into a range from an `System.Data.IDataReader`.

* [`LoadFromDataTable`](https://epplussoftware.com/docs/import-export-data/import/loadfromdatatable/) - Loads data into a range from a `System.Data.DataTable`. Can be used for importing data from a range of sources, like XML (example provided) and databases.

* [`LoadFromCollection`](https://epplussoftware.com/docs/import-export-data/import/loadfromcollection/) - Loads data into a range from an `IEnumerable` using reflection.

* [`LoadFromCollection using attributes`](https://epplussoftware.com/docs/import-export-data/import/loadfromcollection-using-attributes/) - Loads data into a range/table from an `IEnumerable` using reflection. Uses attributes that specify styling, number formats, formulas, etc.

* [`LoadFromDictionaries`](https://epplussoftware.com/docs/import-export-data/import/loadfromdictionaries/) - Loads data into a range from an `IEnumerable` of `ExpandoObject`/dynamic objects (via their `IDictionary<string, object>` interface). Useful for importing json data, example provided.

* [`LoadFromArrays`](https://epplussoftware.com/docs/import-export-data/import/loadfromarrays/) - Loads data into a range from an `IEnumerable` of `object[]` where each object array becomes a row in the worksheet.

You can optionally specify a parameter to create an `ExcelTable` when you use these methods.

### See also

* [Sample 2 - C#](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/tree/master/02-Import%20and%20export) or [Sample 2 - VB](https://github.com/EPPlusSoftware/EPPlus.Samples.VB/tree/master/02-Import%20and%20export)

* [Import/Export data overview](https://epplussoftware.com/docs/import-export-data/)
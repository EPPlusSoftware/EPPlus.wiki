### Load data into a spreadsheet

**From the `Cells` property (`ExcelRange`) you can access these methods to loads data from various sources:**
* [`LoadFromText`](LoadFromText) and [`LoadFromTextAsync`](LoadFromTextAsync)- Read a text file (csv, tsv, etc) and load the data into a range on a worksheet.
* [`LoadFromDataReader`](LoadFromDataReader) and [`LoadFromDataReaderAsync`](LoadFromDataReaderAsync) - Loads data into a range from an `System.Data.IDataReader`
* [`LoadFromDataTable`](LoadFromDataTable) - Loads data into a range from a `System.Data.DataTable`. Can be used for importing data from a range of sources, like XML (example provided) and databases.
* [`LoadFromCollection`](LoadFromCollection) - Loads data into a range from an `IEnumerable` using reflection.
* [`LoadFromCollection using attributes`](LoadFromCollection-using-Attributes) - Loads data into a range/table from an `IEnumerable` using reflection. Uses attributes that specifies styling, number formats, formulas, etc.
* [`LoadFromDictionaries`](LoadFromDictionaries) - Loads data into a range from an `IEnumerable` of `ExpandoObject`/dynamic objects (via their `IDictionary<string, object>` interface. Useful for importing json data, example provided.
* [`LoadFromArrays`](LoadFromArrays) - Loads data into a range from an `IEnumerable` of `object[]` where each object array becomes a row in the worksheet.

You can optionally specify a parameter to create an `ExcelTable` when you use these methods. For more detailed examples, have a look at sample 2 the sample project [Sample-C#](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp) or [Sample-VB](https://github.com/EPPlusSoftware/EPPlus.Samples.VB).

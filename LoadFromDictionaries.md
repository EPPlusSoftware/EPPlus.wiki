> **This page has moved.** The current version of this page is at [**https://epplussoftware.com/docs/import-export-data/import/loadfromdictionaries/**](https://epplussoftware.com/docs/import-export-data/import/loadfromdictionaries/). The EPPlus documentation is no longer updated in this wiki; please use [the EPPlus guides](https://epplussoftware.com/docs/) and update your bookmarks.

**This method loads data from a collection of `IDictionary<string, object>` or [`ExpandoObject`](https://docs.microsoft.com/en-us/dotnet/api/system.dynamic.expandoobject) (which implements the `IDictionary<string, object>` interface) into a spreadsheet.**

**The `LoadFromDictionaries` method is available from version 5.2.1 and higher. You can see this method in action in our [Blazor sample](https://samples.epplussoftware.com/BlazorSamples/Sample1).**

### Basic usage

The main purpose of this method is to support `IEnumerable<ExpandoObject>`, so that is what we will use in these examples. But you can also create your own dictionaries to load the data.

First, let us create a list of `System.Dynamic.ExpandoObject`:

```
dynamic o1 = new ExpandoObject();
o1.Id = 1;
o1.Name = "TestName 1";
o1.Number = 10;
dynamic o2 = new ExpandoObject();
o2.Id = 2;
o2.Name = "TestName 2";
o2.Number = 20;
var items = new List<ExpandoObject>()
{
    o1,
    o2
};

```

Now we can import these objects to a spreadsheet using the `LoadFromDictionaries` method.

```
using (var package = new ExcelPackage())
{
    var sheet = package.Workbook.Worksheets.Add("test");
    var r = sheet.Cells["A1"].LoadFromDictionaries(items);
}

```

### Headers

By supplying the parameter `PrintHeaders` to the `LoadFromDictionaries` method you can add headers to the first row above the data. EPPlus will use the property names/Dictionary keys as header names.

```
sheet.Cells["A1"].LoadFromDictionaries(items, c => c.PrintHeaders = true);

```

The default behaviour is that underscores in the keys will be replaced by a space; the header for a key named "First_name" will be "First name". You can change the behaviour by setting the `HeaderParsingType` on the parameters as below:

```
sheet.Cells["A1"].LoadFromDictionaries(_items, c =>
    {
        c.PrintHeaders = true;
        // this will add a space before every capitalized letter in the key
        c.HeaderParsingType = HeaderParsingTypes.CamelCaseToSpace;
    });

```

### TableStyle

If you supply the parameter `TableStyle`, EPPlus will create a table for the data in the worksheet. The `TableStyles` enum contains over [60 different table styles](https://epplussoftware.com/docs/tables/built-in-table-styles/) to choose from.

```
sheet.Cells["A1"].LoadFromDictionaries(items, true, TableStyles.Dark1);
// alternatively
sheet.Cells["A1"].LoadFromDictionaries(items, c =>
            {
                c.PrintHeaders = true;
                c.TableStyle = TableStyles.Dark1;
            });

```

### Transpose

You can transpose the data from a dictionary by setting the `Transpose` property in `LoadFromDictionariesParams`.

```
var r = sheet.Cells["A1"].LoadFromDictionaries(_items, c =>
    {
        c.Transpose = true;
    });

```

### Filtering keys

If you supply the `Keys` argument, only properties/values matching those keys will be included.

```
using (var package = new ExcelPackage())
{
    var sheet = package.Workbook.Worksheets.Add("test");
    sheet.Cells["A1"].LoadFromDictionaries(_items, false, TableStyles.None, new string[] { "Name", "Number" });
    // alternatively
    sheet.Cells["A1"].LoadFromDictionaries(items, c =>
            {
                // SetKeys takes a params string[] - you can add any number of
                // keys as arguments to this function.
                c.SetKeys("Name", "Number");
            });
}

```

Only the *Name* and *Number* properties will be imported to the spreadsheet; *Id* will be excluded.

### Load data from json

This method is useful for loading JSON data into a spreadsheet. Let's assume that we have this file - `astronauts.json` - with JSON data:

```
[
  {
    "Id": 1,
    "FirstName": "Bob",
    "LastName": "Behnken",
    "LastSpaceFlight" :  "2020-05-30T19:22:45"
  },
  {
    "Id": 2,
    "FirstName": "Doug",
    "LastName": "Hurley",
    "LastSpaceFlight": "2020-05-30T19:22:45"
  },
  {
    "Id": 3,
    "FirstName": "Neil",
    "LastName": "Armstrong",
    "LastSpaceFlight": "1969-07-16T13:32:00"
  }
]

```

Let's load this data into a spreadsheet with this code:

```
// read the file content and deserialize with Json.NET
var jsonString = File.ReadAllText(@"c:\astronauts.json");
var jsonItems = JsonConvert.DeserializeObject<IEnumerable<ExpandoObject>>(jsonString);

// create workbook, import the data and save it
var excelFile = new FileInfo(@"c:\astronauts.xlsx");
using (var package = new ExcelPackage(excelFile))
{
    var sheet = package.Workbook.Worksheets.Add("Astronauts");
    sheet.Cells["A1"].LoadFromDictionaries(jsonItems, c =>
    {
        // Print headers using the property names
        c.PrintHeaders = true;
        // insert a space before each capital letter in the header
        c.HeaderParsingType = HeaderParsingTypes.CamelCaseToSpace;
        // when TableStyle is not TableStyles.None the data will be loaded into a table with the 
        // selected style.
        c.TableStyle = TableStyles.Medium1;
    });
    sheet.Cells["D:D"].Style.Numberformat.Format = "yyyy-mm-dd";
    sheet.Cells[1, 1, sheet.Dimension.End.Row, sheet.Dimension.End.Column].AutoFitColumns();
    package.Save();
}

```

The resulting worksheet will look like this:

![LoadFromDictionaries6](Images/ImportExport/LoadFromDictionaries6.png)

## See also

* [Sample 2.1 (C#)](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/02-Import%20and%20export/01-Load%20data%20from%20collection/LoadingDataWithDynamicObjects.cs) or [Sample 2.1 (VB)](https://github.com/EPPlusSoftware/EPPlus.Samples.VB/blob/master/02-Import%20and%20export/01-Load%20data%20from%20collection/LoadingDataWithDynamicObjects.vb)

* [Import data](https://epplussoftware.com/docs/import-export-data/import/)
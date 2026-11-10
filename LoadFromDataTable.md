> **This page has moved.** The current version of this page is at [**https://epplussoftware.com/docs/import-export-data/import/loadfromdatatable/**](https://epplussoftware.com/docs/import-export-data/import/loadfromdatatable/). The EPPlus documentation is no longer updated in this wiki; please use [the EPPlus guides](https://epplussoftware.com/docs/) and update your bookmarks.

**This method loads a [System.Data.DataTable](https://docs.microsoft.com/en-us/dotnet/api/system.data.datatable) into a spreadsheet.**

### Basic usage

A `DataTable` can be filled with data from various sources, often a database. In this simple example we will create it and fill it ourselves.

```
var table = new DataTable("Astronaut");
table.Columns.Add("Id", typeof(int));
table.Columns.Add("FirstName", typeof(string));
table.Columns.Add("LastName", typeof(string));
// add some data
table.Rows.Add(1, "Bob", "Behnken");
table.Rows.Add(2, "Doug", "Hurley");

//create a workbook with a spreadsheet and load the data table
using(var package = new ExcelPackage())
{
    var sheet = package.Workbook.Worksheets.Add("Astronauts");
    var filledRange = sheet.Cells["A1"].LoadFromDataTable(table);
}

```

This will set the value of cell A1 to 1, B1 to "Bob" and C1 to "Behnken". A2 to 2, B2 to "Doug" and C2 to "Hurley". The return value is the resulting range, containing the added data.

The order of the columns on the worksheet will be the same as in the supplied `DataTable`. You can re-order the columns by using the `DataColumn.SetOrdinal` method:

```
table.Columns["LastName"].SetOrdinal(0);
table.Columns["FirstName"].SetOrdinal(1);
table.Columns["Id"].SetOrdinal(2);

```

### Headers

By supplying the parameter `PrintHeaders` to the `LoadFromDataTable` method you can add headers to the first row above the data.

```
sheet.Cells["A1"].LoadFromDataTable(table, true);
// alternatively from version 5.2.1 or higher
sheet.Cells["A1"].LoadFromDataTable(table, c => c.PrintHeaders = true);

```

EPPlus uses the `Caption` property of the `DataColumn`s of the `DataTable` to set the headers. Per default these will be the column names set when the `DataTable` was created, but you can change the caption to any value, see below (using the example above):

```
table.Columns["FirstName"].Caption = "First name";
table.Columns["LastName"].Caption = "Last name";

```

### TableStyle

If you supply the parameter `TableStyle` EPPlus will create a table for the data in the worksheet. The `TableStyles` enum contains over [60 different table styles](https://epplussoftware.com/docs/tables/built-in-table-styles/) to choose from.

```
var filledRange = sheet.Cells["A1"].LoadFromDataTable(table, true, TableStyles.Dark1);
// if you want access to the created table in the sheet
var excelTable = sheet.Tables.GetFromRange(filledRange);
// alternatively from version 5.2.1 or higher
sheet.Cells["A1"].LoadFromDataTable(table, c =>
            {
                c.PrintHeaders = true;
                c.TableStyle = TableStyles.Dark1;
            });

```

### Transpose

If you supply the parameter `Transpose` EPPlus will transpose the data in the worksheet.

```
var transposed = sheet.Cells["A1"].LoadFromDataTable(table, false , TableStyles.None, true);
//Alternatively
sheet.Cells["A1"].LoadFromDataTable(table, c =>
            {
                c.Transpose = true;
            });

```

### Import XML with System.Data.DataSet

You can use this method to import XML data to a spreadsheet.

Content of astronauts.xml:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Astronauts>
   <Astronaut Id="1">
      <FirstName>Bob</FirstName>
      <LastName>Behnken</LastName>
   </Astronaut>
   <Astronaut Id="2">
      <FirstName>Doug</FirstName>
      <LastName>Hurley</LastName>
   </Astronaut>
</Astronauts>

```

```
var dataSet = new DataSet();
var xml = File.ReadAllText(@"c:\Temp\astronauts.xml");
var reader = XmlReader.Create(new StringReader(xml));
dataSet.ReadXml(reader);
using(var package = new ExcelPackage())
{
    var sheet = package.Workbook.Worksheets.Add("test");
    var table = dataSet.Tables["Astronaut"];
    // default the Id ends up last in the column order. This moves it to the first position.
    table.Columns["Id"].SetOrdinal(0);
    // Set caption for the headers
    table.Columns["FirstName"].Caption = "First name";
    table.Columns["LastName"].Caption = "Last name";
    // call LoadFromDataTable, print headers and use the Dark1 table style
    sheet.Cells["A1"].LoadFromDataTable(table, true, TableStyles.Dark1);
    // AutoFit column width for the entire range
    sheet.Cells[1, 1, sheet.Dimension.End.Row, sheet.Dimension.End.Row].AutoFitColumns();
    package.SaveAs(new FileInfo(@"c:\temp\astronauts.xlsx"));
}

```

This results in the following worksheet:

![LoadFromDataTable5](Images/ImportExport/LoadFromDataTable5.png)

### See also

* [Sample 2.4 (C#)](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/tree/master/02-Import%20and%20export/04-Import%20export%20DataTable) or [Sample 2.4 (VB)](https://github.com/EPPlusSoftware/EPPlus.Samples.VB/tree/master/02-Import%20and%20export/04-Import%20export%20DataTable)

* [Import data](https://epplussoftware.com/docs/import-export-data/import/)
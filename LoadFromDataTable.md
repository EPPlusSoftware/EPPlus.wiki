**This method loads a [System.Data.DataTable](https://docs.microsoft.com/en-us/dotnet/api/system.data.datatable) into a spreadshet.**

### Basic usage
A DataTable can be filled with data from various sources, often a database. In this simple example we will create it and fill it ourselves.

```csharp
var table = new DataTable("Astronauts");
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

### Headers
By supplying the parameter PrintHeaders to the LoadFromDataSet method you can add Headers to the first row above the data.
```csharp
sheet.Cells["A1"].LoadFromDataTable(table, true);
// alternatively from version 5.2.1 or higher
sheet.Cells["A1"].LoadFromDataTable(table, c => c.PrintHeaders = true);
```
EPPlus uses the _Caption_ property of the DataColumn's of the DataTable. Per default these will be the column names set when the DataTable was created, but you can change the caption to any value, see below (using the example above):
```csharp
table.Columns["FirstName"].Caption = "First name";
table.Columns["LastName"].Caption = "Last name";
```
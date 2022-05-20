## So how do I start?

### Installation
EPPlus is distributed via Microsofts package manager [Nuget](https://www.nuget.org/). We refer to [this page](https://docs.microsoft.com/en-us/nuget/) for detailed descriptions on how to get started/use Nuget. Here is a link to the [EPPlus Nuget package](https://www.nuget.org/packages/EPPlus/).
### Good to know
In most cases you probably have some data that you want to move to an Excel spreadsheet, do some styling, maybe add a formula or a chart.

But before we get started, here are some things to keep in mind when you work with EPPlus:  
- _**Cell addresses**_, _**number formats**_ and _**formulas**_ are culture-insensitive,  meaning things might look a little bit different when you write your code.
This is the way OOXML is stored and is then translated to your culture when the workbook is opened in Excel.

- _**Addresses**_ are separated by a comma (,).  
Example `worksheet.Cells["A1:C1,C3"].Style.Font.Bold = true`.

- _**Numberformats**_ use dot for decimal (.) and comma (,) for thousand separator.  
Example `worksheet.Cells["B2:B3"].Style.NumberFormat.Format = "#,##0.00";`.

- _**Formulas**_ use comma (,) to separate parameters. And you should not add the leading equal sign as you do in spreadsheet applications. Here is an example:
`worksheet.Cells["C11"].Formula="SUBTOTAL(9,\"C1:C10\")";`.

### Set the LicenseContext
Before you start to code against EPPlus you need to set the static `ExcelPackage.LicenseContext` property. This can have two different values: `NonCommercial` if you use EPPlus for noncommercial purposes (see the Polyform Noncommercial 1.0 license) or `Commercial` if you have a commercial license. You can set this value directly in the code like this:

```C#
using OfficeOpenXml;
// if you have a commercial license
ExcelPackage.LicenseContext = LicenseContext.Commercial;
// if you are using epplus for noncommercial purposes, see https://polyformproject.org/licenses/noncommercial/1.0.0/
ExcelPackage.LicenseContext = LicenseContext.NonCommercial;
```
You can also set the LicenseContext via configuration, see [this page](https://www.epplussoftware.com/Developers/LicenseException).

## ExcelPackage
The first thing you do is to create an instance to the `ExcelPackage` class. 
To do that you first need to add a using directive to OfficeOpenXml namespace in the top of your file. This is the top namespace in EPPlus;

`using OfficeOpenXml;`

You can now reference the ExcelPackage class directly for your class.
The ExcelPackage class has few different constructors depending on what you want to do...
```C#
        //Creates a blank workbook. Use the using statment, so the package is disposed when we are done.
	using (var p = new ExcelPackage())
        {
           //A workbook must have at least on cell, so lets add one... 
           var ws=p.Workbook.Worksheets.Add("MySheet");
           //To set values in the spreadsheet use the Cells indexer.
           ws.Cells["A1"].Value = "This is cell A1";
           //Save the new workbook. We haven't specified the filename so use the Save as method.
           p.SaveAs(new FileInfo(@"c:\workbooks\myworkbook.xlsx"));
        }
```
You can also specify a workbook directly in the constructor.
```C#
        //Open the workbook (or create it if it doesn't exist)
        var fi=new FileInfo(@"c:\workbooks\myworkbook.xlsx")
	using (var p = new ExcelPackage(fi))
        {
           //Get the Worksheet created in the previous codesample. 
           var ws=p.Workbook.Worksheets["MySheet"];
           Set the cell value using row and column.
           ws.Cells[2, 1].Value = "This is cell A2. Its font style is now set to bold";
           //The style object is used to access most cells formatting and styles.
           ws.Cells[2, 1].Style.Font.Bold=true;
           //Save and close the package.
           p.Save();
        }
```
EPPlus can also work with workbooks as streams. This can be useful when reading files from a web server or you want to pass workbooks without having a physical file. You can also pass a password to the constructor, if the workbook is encrypted.

## What's next?
This wiki contains many examples and introductions to EPPlus functionality. Another good way to learn more about the library is to clone one of our [sample projects](The-Sample-Project) and explore the code.
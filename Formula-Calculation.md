EPPlus supports formula calculation. This means that you can let EPPlus calculate the results of the formulas in a workbook.

This is done by calling the Calculate() method, which is available on Workbook, Worksheet and Range level. When Calculate() is called EPPlus will evaluate the result of the formula and store the result as the Value of the cell - just like Excel do.
Example

```C#
using(var package = new ExcelPackage(new FileInfo(@"c:\temp\tmp.xlsx")))
{
   // calculate all formulas in the workbook
   package.Workbook.Calculate();
   // calculate one worksheet
   package.Workbook.Worksheets["my sheet"].Calculate();
  // calculate a range
  package.Workbook.Worksheets["my sheet"].Cells["A1"].Calculate();
}
```
### Some common mistakes
- Don't use localized function names. Only english names (such as SUM, IF, VLOOKUP, etc) are supported. 
- Don't use semicolon as a separator between function arguments. Only comma is supported. 
- Don't add the leading = sign in your formula. "=SUM(A1:A2)" is wrong, "SUM(A1:A2)" is correct.
### Trouble shooting/Logging
If the formula calculation fails the calculated cells might contain excel errors (#VALUE, #NAME, etc) instead of the expected results. You can attach a logger to the formula parser before you call the Calculate() method - the logfile might be helpful to analyze the error/errors.


```C#
var excelFile = new FileInfo(@"c:\myExcelFile.xlsx");
using (var package = new ExcelPackage(excelFile))
 {
         // Output from the logger will be written to the following file
         var logfile = new FileInfo(@"c:\logfile.txt");
         // Attach the logger before the calculation is performed.
         package.Workbook.FormulaParserManager.AttachLogger(logfile);
         // Calculate - can also be executed on sheet- or range level.
         package.Workbook.Calculate();
         // The following method removes any logger attached to the workbook.
         package.Workbook.FormulaParserManager.DetachLogger();
}
```
### Circular references
By default EPPlus will throw an exception when it detects a circular reference. This feature can be disabled by supplying an instance of ExcelCalculationOption to the Calculate method. If you set the property AllowCircularReferences to true, the formula engine will instead tread cells with circular references as empty values.

EPPlus 5 has improved handling of circular references during calculation compared to EPPlus 4. Functions that should not be affected by circular references such as ROW, ROWS, COLUMN and COLUMN now works as expected and will not throw an exception when they refer to their own cell. If *ExcelCalculationOption.AllowCircularReferences* is set to true a cell containing a circular reference will be handled as a cell containing no value, which is more like Excel handles it after the initial warning you will get.

#### Configuration
You can configure the behaviour of the formula engine regarding circular references via your applications configuration settings. This way you don't have to set the ExcelCalculationOption property each time you call Calculate().

__.NET Core__ (appsettings.json)
``` json
{
  "EPPlus": {
    "ExcelPackage": {
      "LicenseContext": "Commercial",
      "AllowCircularReferences" :  "true"
    }
  }
}
```
__.NET Framework__ (app.config/web.config)
``` xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <appSettings>
    <add key="EPPlus:ExcelPackage.LicenseContext" value="Commercial" />
    <add key="EPPlus:ExcelPackage.AllowCircularReferences" value="false" />
  </appSettings>
</configuration>
```
### Excel compatibility
The following features of Excel are currently not supported by EPPlus when it comes to Formula caluclation: Array Formulas, the Intersect operator, references to external workbooks.

We are are trying to keep EPPlus compatible with the most common functions in Excel, but it does not support all functions. See this page - [[Supported functions]]. You can also [[add your own implementation|Implementing missing or new Excel functions]] of functions in runtime, see the Samples project (available in a separate repository).

### Floating point precision
Internally Excel stores numbers in the IEEE 754 binary 64-bit floating point format. In EPPlus we use the [.NET double](https://docs.microsoft.com/en-us/dotnet/api/system.double) struct, which is same size and conforms to the same standard. Since some decimal numbers can't be exactly represented with a float number, these might look like a small error when you see the result of a calculation.

Here is a simple example where two doubles are added that you can try yourself in Visual Studios Immediate Window:

```
1.1d + 2.2d
3.3000000000000003
```

As you can see the result is not 3.3 as one would expect. Excel round these values to 15 significant decimals and (we would guess) has the ability to round this to a user friendly format in the user interface.

So when you see these small deviations from what Excel shows you, it is because EPPlus returns the "raw" result from the calculation based on mathematical operations on floating point numbers. It currently contains no functionality to round these numbers to the "exact" mathematical number.

Here is a [good article](https://www.microsoft.com/en-us/microsoft-365/blog/2008/04/10/understanding-floating-point-precision-aka-why-does-excel-give-me-seemingly-wrong-answers/) on this topic.
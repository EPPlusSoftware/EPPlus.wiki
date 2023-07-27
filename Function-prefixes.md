**Some newer functions in Excel needs to have prefixes when added to the Formula property via EPPlus. The most common prefix is "**_xlfn.**". EPPlus will handle these attribute when calculating workbook that already contains these attributes (as the workbook most likely was created by Excel), but when you add your own formulas via EPPlus you need to be aware of this.**

Here is an example: 
```cs
sheet.Cells["A1"].Formula = "DAYS($B$1+1,H5)";
sheet.Calculate(); // this will result in a #NAME error in cell A1 when opened in Excel
```
The DAYS function is one of the functions that needs to have an **_xlfn.** prefix
```cs
sheet.Cells["A1"].Formula = "_xlfn.DAYS($B+1,H5)";
sheet.Calculate(); // this will work
```

We refer to Microsofts documentation on which functions that requires attributes. [Here is one page](https://support.microsoft.com/en-us/office/issue-an-xlfn-prefix-is-displayed-in-front-of-a-formula-882f1ef7-68fb-4fcd-8d54-9fbb77fd5025) that addresses this issue.  
A list of functions requiring prefix can be found [here](https://learn.microsoft.com/en-us/openspecs/office_standards/ms-xlsx/5d1b6d44-6fc1-4ecd-8fef-0b27406cc2bf?redirectedfrom=MSDN)
**Headers and Footers of printed worksheets are set via the `ExcelWorksheet.HeaderFooter` property.**

### Set a header
If you want the same header when printing the worksheet, use the `ExcelWorksheet.HeaderFooter.OddHeader` property.
```csharp
using(var package = new ExcelPackage())
{
   var sheet = package.Workbook.Worksheets.Add("Sheet1");
   // add a logo to upper left corner
   using(var fs = new FileStream(@"c:\images\myLogo.jpg", FileMode.Open))
   {
      var drawing = sheet.HeaderFooter.OddHeader.InsertPicture(fs, ePictureType.Jpg, PictureAlignment.Left);
      // you can use the drawing instance to change Height, Width, etc.
   }
   // add todays date to the upper right corner
   sheet.HeaderFooter.OddHeader.RightAlignedText = ExcelHeaderFooter.CurrentDate;
}
```
![HeaderFooter1](Images/HeaderFooter1.PNG)

### OddHeader and EvenHeader
When setting values both `ExcelWorksheet.HeaderFooter.OddHeader` and `ExcelWorksheet.HeaderFooter.EvenHeader` these will be used on every second page respectively, starting with OddHeader. See example below

```csharp
// for odd page numbers - add a logo to upper left corner
using var fs1 = new FileStream(imgPath1, FileMode.Open);
var img = sheet.HeaderFooter.OddHeader.InsertPicture(fs1, ePictureType.Jpg, PictureAlignment.Left);
img.Height = 20;
img.Width = 100;

// for even page numbers - add a logo to upper left corner
using var fs2 = new FileStream(imgPath2, FileMode.Open);
var img2 = sheet.HeaderFooter.EvenHeader.InsertPicture(fs2, ePictureType.Jpg, PictureAlignment.Right);
img2.Height = 20;
img2.Width = 100;

sheet.HeaderFooter.OddHeader.RightAlignedText = ExcelHeaderFooter.CurrentDate;
sheet.HeaderFooter.EvenHeader.LeftAlignedText = ExcelHeaderFooter.CurrentDate;
```

### See also
- [Sample 1.1-C#](<https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/01-Workbook worksheet and ranges/01-Create a simple workbook/GettingStartedSample.cs>) and [sample 1.1-VB](<https://github.com/EPPlusSoftware/EPPlus.Samples.VB/blob/master/01-Workbook worksheet and ranges/01-Create a simple workbook/GettingStartedSample.vb>) has more examples on how to add headers/footers.

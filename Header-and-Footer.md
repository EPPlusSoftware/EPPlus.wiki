**Headers and Footers of printed worksheets are set via the `ExcelWorksheet.HeaderFooter` property.**

### Set a header
If you want the same header on all pages when printing the worksheet, use the `ExcelWorksheet.HeaderFooter.OddHeader` property only.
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
// for odd page numbers - add an image in the upper left corner
using var fs1 = new FileStream(imgPath1, FileMode.Open);
sheet.HeaderFooter.OddHeader.InsertPicture(fs1, ePictureType.Jpg, PictureAlignment.Left);

// for even page numbers - add an image in the upper right corner
using var fs2 = new FileStream(imgPath2, FileMode.Open);
sheet.HeaderFooter.EvenHeader.InsertPicture(fs2, ePictureType.Jpg, PictureAlignment.Right);


sheet.HeaderFooter.OddHeader.RightAlignedText = ExcelHeaderFooter.CurrentDate;
sheet.HeaderFooter.EvenHeader.LeftAlignedText = ExcelHeaderFooter.CurrentDate;
```

### Insert auto text
As demonstrated in the examples above you can insert various values by using static constants from the `ExcelHeaderFooter` class. See table below:

|Field | Description |
|:----|:----|
|`PageNumber` | Page number of the current printed page|
|`NumberOfPages` | Total number of printed pages|
|`FontColor` |Text font color|
|`SheetName` |The name of the printed worksheet |
|`FilePath` |File path of the workbook|
|`FileName` |File name of the workbook|
|`CurrentDate`|The current date|
|`CurrentTime` | The current time |
|`Image` |Background image of the printed sheet|
|`OutlineStyle`|Outline style|
|`ShadowStyle` |Shadow style|

### Footers
Works as headers (see above), but use `ExcelWorksheet.HeaderFooter.OddFooter` and `ExcelWorksheet.HeaderFooter.EvenFooter` instead.

### See also
- [Sample 1.1-C#](<https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/01-Workbook worksheet and ranges/01-Create a simple workbook/GettingStartedSample.cs>) and [sample 1.1-VB](<https://github.com/EPPlusSoftware/EPPlus.Samples.VB/blob/master/01-Workbook worksheet and ranges/01-Create a simple workbook/GettingStartedSample.vb>) has more examples on how to add headers/footers.

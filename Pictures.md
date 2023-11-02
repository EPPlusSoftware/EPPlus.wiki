## Pictures
EPPlus supports adding pictures/images from a file, a stream or via an image object. 

### The AddPicture method
Pictures are added to worksheets via the `AddPicture` method, which is accessed via the `Drawings` property on `ExcelWorksheet`. This method has many overloads and returns an `ExcelPicture` instance. Via the properties of `ExcelPicture` you can set properties like size, border, fill and other effects.

The `ExcelPicture` class also has an `Image` property that represents the actual image. See [the ExcelImage class](#the-excelimage-class) below.
### Example
Adding a picture/image to the workbook will work in a very similar way as adding a [Shape](Shapes)
```C#
//Add an jpg image and apply some effects (EPPlus 6+ interface).
var pic = worksheet.Drawings.AddPicture("Landscape", new FileInfo("c:\\temp\\LandscapeView.jpg"));
pic.SetPosition(2, 0, 1, 0);
pic.Effect.SetPresetShadow(ePresetExcelShadowType.OuterBottomRight);
pic.Effect.OuterShadow.Distance = 10;
pic.Effect.SetPresetSoftEdges(ePresetExcelSoftEdgesType.SoftEdge5Pt);
```
![Landscape](Images/Pictures/Landscape1.png)
### The `ExcelImage` class
From EPPlus 6, the `ExcelImage` class replaces all `System.Drawing.Common.Image` properties (see list above). 
|Properties|Description
| ----------- | ----------- |
| `ImageBytes`&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | The image as a byte-array                                    |
| `Type`        | The type of image, for example jpg, gif or svg               |
| `Bounds`      | The bounds and resolution of the image                       |
------
|Methods|Description
| ----------- | ----------- |
| `SetImage(string)`| Sets the image from a file path &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; |
| `SetImage(FileInfo)`  | Sets the image from a FileInfo object    |
| `SetImage(byte[], ePictureType)`  | Sets the image from a byte array    |
| `SetImage(Stream, ePictureType)`  | Sets the image from a stream    |
| `SetImage(ExcelImage)`  | Sets the image from another image object |
| `SetImageAsync(string)`    | Sets the image from a file path             |
| `SetImageAsync(FileInfo)`  | Sets the image from a FileInfo object    |
| `SetImageAsync(Stream, ePictureType)`  | Sets the image from a stream    |
## See also
[Sample 5.1 (C#)](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/tree/master/05-Drawings%20charts%20and%20themes/01-Shapes%20and%20images) or [Sample 5.1 (VB)](https://github.com/EPPlusSoftware/EPPlus.Samples.VB/tree/master/05-Drawings%20charts%20and%20themes/01-Shapes%20and%20images)
## Pictures
EPPlus supports adding pictures/images from a file, a stream or via an image object. 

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
## See also
[Sample 5.1 (C#)](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/tree/master/05-Drawings%20charts%20and%20themes/01-Shapes%20and%20images) or [Sample 5.1 (VB)](https://github.com/EPPlusSoftware/EPPlus.Samples.VB/tree/master/05-Drawings%20charts%20and%20themes/01-Shapes%20and%20images)
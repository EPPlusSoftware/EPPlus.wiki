## Shapes
Supports adding 187 different types of shapes with multiple ways of formatting. 
### Example
```C#
var shape = ws.Drawings.AddShape("txtDesc", eShapeStyle.Rect);
shape.SetPosition(1, 5, 6, 5);  //Position Row, RowOffsetPixels, Column, ColumnOffsetPixels
shape.SetSize(400, 200);        //Size in pixels
shape.EditAs = eEditAs.Absolute;
shape.Text = "This example demonstrates how to create various drawing objects like pictures, shapes and charts.\n\r\n\rThe first sheet contains all subdirectories and files with an icon, name, size and dates.\r\n\r\nThe second sheet contains statistics about extensions and the top-10 largest files.";
shape.Fill.Style = eFillStyle.SolidFill;
shape.Fill.Color = Color.DarkSlateGray;
shape.Fill.Transparancy = 20;
shape.TextAnchoring = eTextAnchoringType.Top;
shape.TextVertical = eTextVerticalType.Horizontal;
shape.TextAnchoringControl=false;

shape.Effect.SetPresetShadow(ePresetExcelShadowType.OuterRight);
shape.Effect.SetPresetGlow(ePresetExcelGlowType.Accent3_8Pt);
```
![Shape](Images/Shapes/Shape1.png)
## See also
[Sample 5.1 (C#)](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/tree/master/05-Drawings%20charts%20and%20themes/01-Shapes%20and%20images) or [Sample 5.1 (VB)](https://github.com/EPPlusSoftware/EPPlus.Samples.VB/tree/master/05-Drawings%20charts%20and%20themes/01-Shapes%20and%20images)
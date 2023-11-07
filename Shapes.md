**EPPlus supports adding 187 different types of shapes (defined by the [`eShapeStyle`](https://github.com/EPPlusSoftware/EPPlus/blob/develop7/src/EPPlus/Drawing/Enums/eShapeStyle.cs) enum) with multiple ways of formatting.**
### Example 1 - add a textbox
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

### Example 2 - add a smiley face
```C#
//Drawing with a pattern fill
var shape = worksheet.Drawings.AddShape("PatternFill", eShapeStyle.SmileyFace);
shape.SetPosition(0, 5, 4, 5);
shape.SetSize(250, 250);
shape.Fill.Style = eFillStyle.PatternFill;
shape.Fill.PatternFill.PatternType = eFillPatternStyle.DiagBrick;
shape.Fill.PatternFill.BackgroundColor.SetPresetColor(ePresetColor.Yellow);
shape.Fill.PatternFill.ForegroundColor.SetSystemColor(eSystemColor.GrayText);
shape.Border.Width = 2;
shape.Border.Fill.Style = eFillStyle.SolidFill;
shape.Border.Fill.SolidFill.Color.SetHslColor(90, 50, 25);
shape.Font.Fill.Color = Color.Black;
shape.Font.Bold = true;
shape.Text = "Smiley With Pattern Fill";
```

![Shape2](Images/Shapes/Shape2a.PNG)

### Read existing shapes
The `Drawings` collection can contain different type of objects (beside Shapes it might also contain [Pictures](Pictures), [Charts](Charts) and [Form Controls](Form-Controls)).Here is how you can filter out the Shapes for a worksheet and cast them to the specialized `ExcelShape` type:

```C#
var shapes = worksheet.Drawings.Where(x => x.DrawingType == eDrawingType.Shape).Select(x => x.As.Shape);
foreach(var shape in shapes)
{
    var name = shape.Name;
    var shapeStyle = shape.Style;
    // etc
}
```
### Re-arrange vertically
As with any other `Drawing` you can use the `SendToBack` and `BringToFront` methods to adjust how a Shape is located vertically compared with other `Drawings`.
```C#
shape.BringToFront();
// or
shape.SendToBack();
```
### Remove a Shape
You can remove a shape from a worksheet via the `Drawings.Remove` method.

```C#
// remove by instance
var itemToRemove = worksheet.Drawings.Where(x => x.Name == "myShape").FirstOrDefault();
if(itemToRemove != null)
{
    worksheet.Drawings.Remove(itemToRemove);
}

// remove by index
worksheet.Drawings.Remove(0);

// remove by name
worksheet.Drawings.Remove("myShape");
```

## See also
[Sample 5.1 (C#)](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/tree/master/05-Drawings%20charts%20and%20themes/01-Shapes%20and%20images) or [Sample 5.1 (VB)](https://github.com/EPPlusSoftware/EPPlus.Samples.VB/tree/master/05-Drawings%20charts%20and%20themes/01-Shapes%20and%20images)
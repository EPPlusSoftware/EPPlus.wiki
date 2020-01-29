Shapes, Pictures and Charts are all added via the Drawings collection of the ExcelWorksheet class.
EPPlus 5 supports several new styling features for Drawing objects like shadows, glows, blurs and 3D effects.
For example 
```C#
            //Add the textbox
            var shape = ws.Drawings.AddShape("myShape", eShapeStyle.Rect);
            shape.SetPosition(1, 5, 6, 5);       //Position Row, RowOffsetPixels, Column, ColumnOffsetPixels
            shape.SetSize(400, 200);             //Size in pixels
            //Add some effects and set the text
            shape.Effect.SetPresetShadow(ePresetExcelShadowType.OuterBottomRight);
            shape.Effect.OuterShadow.Distance = 10;
            shape.Effect.SetPresetSoftEdges(ePresetExcelSoftEdgesType.SoftEdge5Pt);
            shape.Text = "This is a rectangular shape.";
```
Adding an image to the workbook will work very similar way.
```C#
            var img = Image.FromFile("image.jpg");
            var pic = ws.Drawings.AddPicture(myPicture, img);
            shape.SetPosition(3, 0, 3, 0)       //Position Row, RowOffsetPixels, Column, ColumnOffsetPixels
```
To add a chart use the AddChart method...
```C#
            //Add the piechart
            var pieChart = ws.Drawings.AddPieChart("crtExtensionsSize", ePieChartType.PieExploded3D);
            //Set top left corner to row 1 column 2
            pieChart.SetPosition(1, 0, 2, 0);
            pieChart.SetSize(400, 400);
            pieChart.Series.Add(ExcelRange.GetAddress(3, 2, row-1, 2), ExcelRange.GetAddress(3, 1, row-1, 1));

            pieChart.Title.Text = "Extension Size";
            //Set datalabels and remove the legend
            pieChart.DataLabel.ShowCategory = true;
            pieChart.DataLabel.ShowPercent = true;
            pieChart.DataLabel.ShowLeaderLines = true;
            pieChart.Legend.Remove();
```

For more details have a look at sample 14 & 15 in the sample project [Sample-.NET Framework](/EPPlusSoftware/EPPlus.Sample.NetFramework) or [Sample-.NET Framework](/EPPlusSoftware/EPPlus.Sample.NetCore).

You can create/modify/remove all types of Excel charts with EPPlus. It supports all Excel 2019 chart types with modern chart styling.

### Example 1 - add a Pie chart
To add a chart use the `AddChart` method or even better its typed variant (in this case `AddPieChart`).
```C#
//Add the piechart
var pieChart = worksheet.Drawings.AddPieChart("crtExtensionsSize", ePieChartType.PieExploded3D);
//Set top left corner to row 1 column 2
pieChart.SetPosition(1, 0, 2, 0);
pieChart.SetSize(400, 400);
// chartRange is the range used for the series, in this case ws.Cells["A3:B14]
pieChart.Series.Add(chartRange.TakeSingleColumn(1), chartRange.TakeSingleColumn(0));

pieChart.Title.Text = "Extension Size";
//Set datalabels and remove the legend
pieChart.DataLabel.ShowCategory = true;
pieChart.DataLabel.ShowPercent = true;
pieChart.DataLabel.ShowLeaderLines = true;
pieChart.Legend.Remove();
```

![Piechart](Images/Charts/Piechart1.png)

### Example 2 - add a Sunburst chart
From EPPlus 5.2, all chart types are supported, even newer types like Sunburst Charts and Region Maps. 

Here's a piece of code from the sample project showing how to add a Sunburst Chart:
```C#
var ws = package.Workbook.Worksheets.Add("Sunburst & Treemap Chart");
var range = await LoadSalesFromDatabase(connectionString, ws);

var sunburstChart = ws.Drawings.AddSunburstChart("SunburstChart1");
var r1 = range.SkipRows(1).SkipColumns(3);
var r2 = range.SkipRows(1).TakeColumns(3);
var sbSerie = sunburstChart.Series.Add(r1, r2);
sbSerie.HeaderAddress = ws.Cells["D1"];
sunburstChart.SetPosition(1, 0, 6, 0);
sunburstChart.SetSize(800, 800);
sunburstChart.Title.Text = "Sales";            
sunburstChart.Legend.Add();
sunburstChart.Legend.Position = eLegendPosition.Bottom;
sbSerie.DataLabel.Add(true, true);
sunburstChart.StyleManager.SetChartStyle(ePresetChartStyle.SunburstChartStyle3);
```
![Sunburst](Images/Charts/Sunburst1.png)

## See also
- [Styling charts](Styling-charts)
- [Using chart templates](Using-chart-templates)
- [Chart samples](Chart-samples)
- [List of supported charts](Supported-Charts)

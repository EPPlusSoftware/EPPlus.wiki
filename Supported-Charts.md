EPPlus from version 5.2 supports all Excel 2019 chart types.

### Samples
These samples demonstrates how to add a number of different chart types.
| Sample | C# | VB.NET |
| :--- | :--- | :--- |
|Box Whisker Histogram|[BoxWhiskerHistogramChartSample.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/BoxWhiskerHistogramChartSample.cs)||
|Chart template|[ChartTemplateSample.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/ChartTemplateSample.cs)||
|Bubble chart|[ChartWorksheetSample.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/ChartWorksheetSample.cs)||
|Charts and themes|[ChartsAndThemesSample.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/ChartsAndThemesSample.cs)||
|Column chart with legend|[ColumnChartsWithLegendSample.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/ColumnChartsWithLegendSample.cs)||
|Funnel chart|[FunnelChartSample.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/FunnelChartSample.cs)||
|Line chart|[LineChartsSample.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/LineChartsSample.cs)||
|Radar chart|[RadarChartSample.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/RadarChartSample.cs)||
|Region map|[RegionMapChartSample.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/RegionMapChartSample.cs)||
|Scatter chart|[ScatterChartSample.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/ScatterChartSample.cs)||
|Stock chart|[StockChartSample.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/StockChartSample.cs)||
|Sunburst and treemap|[SunburstAndTreemapChartSample.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/SunburstAndTreemapChartSample.cs)||
|Three dimensional charts|[ThreeDimensionalCharts.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/ThreeDimensionalCharts.cs)||
|Waterfall chart|[WaterfallChartSample.cs](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/blob/master/05-Drawings%20charts%20and%20themes/03-Charts%20and%20themes/WaterfallChartSample.cs)||

### Supported Charts and Styles
| Chart type          | Chart Style                      | Remark
| :------------------ | :------------------------------ | ------
| **Column Chart**    | All Excel 2019 chart styles      | 
|    Clustered        |                                  |
|    Stacked          |                                  |
|    100 % Stacked    |                                  |
| **Column Chart 3D** | All Excel 2019 chart styles      | Box, Pyramid, Partial Pyramid, Cone, Partial Cone, Cylinder
|    Clustered        |                                  |
|    Stacked          |                                  |
|    100 % Stacked    |                                  |
|    3D Column        |                                  | With secondary Axis
| **Bar Chart**       | All Excel 2019 chart styles      | 
|    Clustered        |                                  |
|    Stacked          |                                  |
|    100 % Stacked    |                                  |
| **Bar Chart 3D**    | All Excel 2019 chart styles      | Box, Pyramid, Partial Pyramid, Cone, Partial Cone, Cylinder
|    Clustered        |                                  |
|    Stacked          |                                  |
|    100 % Stacked    |                                  |
|    3D Column        |                                  | With secondary Axis
|  **Line Chart**     | All Excel 2019 chart styles
|    Line             |                                  |
|    Stacked          |                                  |
|    100 % stacked    |                                  |
|    Line with markers|                                  |
|    Stacked with markers       |                                  |
|    100 % stacked with markers|                                  |
|  **Pie Chart**     | All Excel 2019 chart styles
|    Pie
|    Pie of Pie
|    Bar of Pie
|    Pie 3D
|    Pie Exploded
|  **Doughnut Chart**
|  **Area Chart**     | All Excel 2019 chart styles
|    Area             |                                  |
|    Stacked          |                                  |
|    100 % stacked    |                                  |
|  **Area 3D Chart**  | All Excel 2019 chart styles
|    Area             |                                  |
|    Stacked          |                                  |
|    100 % stacked    |                                  |
|  **Scatter Chart**
|  Scatter            | All Excel 2019 chart styles
|  With smooth lines
|  With smooth lines and markers
|  With stright lines 
|  With stright lines and markers
|  **Bubble Chart**   | All Excel 2019 chart styles
|  Bubble
| Bubble 3D
| **Stock Chart**     | All Excel 2019 chart styles
| High-Low-Close
| Open-High-Low-Close
| Volume-High-Low-Close
| Volume-Open-High-Low-Close
| **Surface Chart**   |Limited|
| Surface
| Wireframe 3D
| Contour
| Wireframe contour
|  **Radar Chart**|All Excel 2019 chart styles
| Radar
| With markers
| Filled 
| **Sunburst Chart**|All Excel 2019 chart styles
| **Treemap Chart**|All Excel 2019 chart styles
| **Histogram Chart**|All Excel 2019 chart styles
| Histogram
| Histogram with Pareto line
| **Box & Whisker Chart**|All Excel 2019 chart styles
| **Waterfall Chart**|All Excel 2019 chart styles
| **Funnel Chart**|All Excel 2019 chart styles
| **Region Map Chart**|All Excel 2019 chart styles|EPPlus relies on Excel to create the map data.
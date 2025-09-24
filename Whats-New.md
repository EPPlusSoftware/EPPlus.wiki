# What is new in EPPlus version 5+
For more details see our feature page at our web site, https://www.epplussoftware.com/en/Developers/Features
## Formula calculation supporting array formulas
* [Support for 8 LAMBDA style functions](https://github.com/EPPlusSoftware/EPPlus/wiki/Using-LAMBDA-functions)
* [Dynamic array formulas](Dynamic-arrayformulas)
* [Legacy array formulas](Legacy-arrayformulas)
* Implicit intersection
* Intersect operator.
* Better support for colon operator with functions.
* 307 new [functions](Supported-Functions) since EPPlus 4.
## VBA Signatures
* [Newer VBA signatures](VBA#sign-your-vba-code), EPPlus now supports the Legacy, Agile and V3 signatures.
* Possibility to set the Hash Algorithm - MD5, SHA1, SHA256, SHA384 or SHA512.
## System.Drawing.Common dependency removed (non-Windows)
* From EPPlus 6 EPPlus will use internal functionality that replaces `System.Drawing.Common/libgdiplus` on non windows platforms.
## [HTML/Css export](HTML-Export)
  * Export html/css from worksheet ranges and tables
## [JSON export](JSON-Export)
  * Export json data from worksheet ranges and tables 
##  Filter support
  * Value filters
  * Date group filters
  * Custom filters
  * Top 10 filters  
  * Dynamic filters
## Extended support for Pivot tables
* Filters
* Calculated columns 
* Support for shared caches
* [Pivot table slicers](Pivot-Table-filters-and-slicers)
* Create and modify custom pivot table styles
* [Style pivot tables using pivot areas](Pivot-table-styling-via-Pivot-Areas)
* [Sorting](Pivot-table-sorting)
* [Show Value As for data fields](Data-field-ShowDataAs)
* [Pivot table calculation](Calculating-Pivot-tables)
## Tables
* [Filters and slicers](Table-filters-and-slicers)
* [Sorting](Sorting-Tables)
## Ranges
* [Sorting enhancments](Sorting-ranges)
* Saving Range To Csv or a Data Table or map to a collection of T
  * [`ExcelRange.ToText`](ToText)
  * [`ExcelRange.ToTextAsync`](ToText)
  * [`ExcelRange.SaveToText`](SaveToText)
  * [`ExcelRange.SaveToTextAsync`](SaveToText)
  * [`ExcelRange.ToDataTable`](ToDataTable)
  * [`ExcelRange.ToCollection<T>`](ToCollection)
* [Take and Skip column/rows from a range](Taking-and-skipping-columns-from-a-range)
##  Async support
  * Several new async functions
     * `ExcelPackage.SaveAsync`
     * `ExcelPackage.SaveAsAsync`
     * `ExcelPackage.GetAsByteArrayAsync`
     * `ExcelPackage.LoadAsync`
     * `ExcelRange.LoadFromDataReaderAsync`
     * `ExcelRange.LoadFromTextAsync`
##  Theme support
  * Creating and modifying theme properties.
  * Loading and applying theme files (.thmx)
##  Drawing enhancements
  * New `ColorManger`, that adds support for theme colors, HSL colors, preset colors, rgb colors, rgb percentage colors and system colors.
    Also adds support for color transformations with effects like alpha, shade, hsl, rgb and more.
  * New `FillManager` to support solid fills, gradient fills, pattern fills and blip fills.
  * Support for numerous effects and 3D styling for drawing objects.
  * Applying predefined glow, reflection, shadow and 3d effects
##  Chart enhancments
  * Support for all Excel 2019 chart types, with 12 new types from EPPlus 5.2:
	* Four types of stock charts: High-Low-Close, Open-High-Low-Close, Volume-High-Low-Close and Volume-Open-High-Low-Close
	* Sunburst Chart
	* Treemap Chart
	* Histogram Chart
	* Pareto Chart
	* Funnel Chart
	* Waterfall Chart	
	* Box &amp; Whiskter Chart
	* Region Map Chart.
  * New chart `StyleManager` to support over 100 Excel build-in style for all EPPlus supported chart types
  * Loading and applying chart templates files (.crtx).
  * Loading and applying chart style xml and color xml (can be extracted from a .xlsx package).
  * New typed methods to add charts to the drawings collection. For example, `AddPieChart` or `AddLineChart`.
  * New typed `Series` collection to more easily access chart specific typed series.
  * Errorbars, High-Low lines, Drop lines and Up/Down bars
  * New `As` property to the Drawing, ConditionalFormatting and Datavalidation objects for easier type cast. For example `var sunburstChart = worksheet.Drawings[0].As.Chart.SunburstChart;` or `var listDv = sheet.DataValidations.First().As.ListValidation;`
  *Support for adding Shapes and Pictures inside the chart.
## Ignore Errors
* Support for ignoring errors on cell ranges
## Threaded Comments
* See [this wiki page](Threaded-Comments)
## External links
* See [this wiki page](External-links)
# Slicers
* Table Slicers, see [Table filters and slicers](Table-filters-and-slicers)
* Pivot Table Slicers, see [Filters and slicers](Pivot-Table-filters-and-slicers)
## Formula calculation
* [Dynamic array formulas](Dynamic-arrayformulas)
* [Legacy array formulas](Legacy-arrayformulas)
* Improved functionality for [circular references](Circular-references)
* More Excel compatible handling of floatnumbers/rounding, see [this wiki page](Formula-Calculation#floating-point-precision)
* 307 new functions: See full list [here](https://github.com/EPPlusSoftware/EPPlus/wiki/Supported-Functions)
## Form controls
* See [this wiki page](Form-Controls)
## Creating custom named table styles
* Create custom styles that can be applied to tables, pivot table or both from scratch or use a build in style as template.
* Create custom styles for slicers from scratch or use a build in style as template.
* See [this wiki page](Working-with-custom-named-table--or-slicer--styles)

## What is new in EPPlus 5
For more detalils see our feature page at our web site, https://www.epplussoftware.com/en/Developers/Features
#  Filter support
  * Value filters
  * Date group filters
  * Custom filters
  * Top 10 filters  
  * Dynamic filters
# Extended support for Pivot tables
* Filters
* Calculated columns 
* support for shared caches
* Pivot table slicers
# Table Slicers
# Saving Range To Csv or a Data Table
  * `ExcelRange.ToText`
  * `ExcelRange.ToTextAsync`
  * `ExcelRange.SaveToText`
  * `ExcelRange.SaveToTextAsync`
  * `ExcelRange.ToDataTable`
#  Async support
  * Several new async functions
     * `ExcelPackage.SaveAsync`
     * `ExcelPackage.SaveAsAsync`
     * `ExcelPackage.GetAsByteArrayAsync`
     * `ExcelPackage.LoadAsync`
     * `ExcelRange.LoadFromDataReaderAsync`
     * `ExcelRange.LoadFromTextAsync`
#  Theme support
  * Creating and modifying theme properties.
  * Loading and applying theme files (.thmx)
#  Drawing enhancments
  * New `ColorManger`, that adds support for theme colors, HSL colors, preset colors, rgb colors, rgb percentage colors and system colors.
    Also adds support for color transformations with effects like alpha, shade, hsl, rgb and more.
  * New `FillManager` to support solid fills, gradient fills, pattern fills and blip fills.
  * Support for numerous effects and 3D styling for drawing objects.
  * Applying predefined glow, reflection, shadow and 3d effects
#  Chart enhancments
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
# Ignore Errors
# Threaded Comments
* Support for ignoring errors on cell ranges
# Formula calculation
* Improved functionality for [circular references](Circular-references)
* New functions: See full list [here](https://github.com/EPPlusSoftware/EPPlus/wiki/Supported-Functions)
   * IFS 
   * SWITCH
   * WORKDAY.INTL
   * TYPE 
   * ODD 
   * EVEN 
   * DAYS 
   * NUMBERVALUE 
   * UNICHAR 
   * UNICODE 
   * CLEAN 
   * TRIM
   * CONCAT
  	* FACTDOUBLE
	* COMBIN
	* COMBINA
	* SEC
	* SECH
	* CSC
	* CSCH
	* COT
	* COTH
	* RADIANS
	* ACOT
	* ACOTH
	* ROMAN
	* GCD
	* LCM
	* FLOOR.PRECISE
	* CEILING.PRECISE
	* MROUND
	* ISO.CEILING
	* FLOOR.MATH
	* CEILING.MATH
	* SUMXMY2
	* SUMX2MY2 
	* SUMX2PY2
	* SERIESSUM
	* CONVERT
	* DELTA
	* BIN2DEC
	* BIN2HEX
	* BIN2OCT
	* DEC2BIN
	* DEC2HEX
	* DEC2OCT
	* HEX2BIN
	* HEX2DEC
	* HEX2OCT
	* OCT2BIN
	* OCT2DEC
	* OCT2HEX
	* BITLSHIFT
	* BITAND
	* BITOR
	* BITRSHIFT
	* BITXOR
	* NPV 
	* PV
	* RATE
	* NPER
	* FV
	* IRR
	* MIRR
	* PPT
	* IPMT
	* SYD
	* SLN
	* DDB
	* FVSCHEADULE
	* NOMINAL 
	* EFFECT
	* XNPV
	* ISPMT
	* COUPDAYSBS
	* COUPDAYS
	* COUPDAYSNC
	* COUPNCD
	* COUPNUM
	* COUPPCD
	* PDURATION
	* RRI
	* ERF
	* ERF.PRECISE
	* ERFC
	* ERFC.PRECISE
	* CUMIPMT
	* PRICE
	* BESSELI
	* BESSELJ
	* BESSELK
	* BESSELY
	* CUMPRINC
	* DURATION
	* DISC
	* PERCENTRANK
	* PERCENTRANK.INC

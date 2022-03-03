**EPPlus 6 introduces the ability to export a table or a range to HTML/CSS.  The best way to get started with this functionality is to have a look at the examples in our [web samples project](https://samples.epplussoftware.com/HtmlExport)**

## Overview
### Html
The html is always exported as a html table. The html has support for accessibility (aria-\*) attributes that can be configured when exporting the data. You can also get the raw cell data and javascript compatible datatypes included via data-* attributes in order to use the exported table not only as a UI element but also as a data carrier.

### Style/css
EPPlus separates styling from html and creates a separate stylesheet (css) for the exported data. The classes in this stylesheet are created based on the internal Excel styles. This is per default based on the built in Office theme, but you can easily switch to another theme as demonstrated our [html sample 1](https://samples.epplussoftware.com/HtmlExport/ExportTable1).

## The data-* attributes
In html you can add attributes that starts with "data-", followed by any word of your choice. In EPPlus we have added two attributes to the exported table elements: _data-value_ and _data-datatype_.
### data-datatype
This attribute is added either on the _table.thead.tr.th_ element or on the _table.tbody.tr.td_ element. See the table below for how the .NET datatypes from EPPlus are mapped to the exported html.
| .NET data type                 | Exported datatype name        | Comment                |
|:-------------------------------|:--------------------------|:-----------------------|
|bool                            | boolean                   | Exported as 1/0        |
|Byte, Sbyte, UInt16, UInt32, UInt64, Int16, Int32, Int64, Decimal, Double, Single (float) | number | All types mapped to the single number datatype |
|DateTime                        | datetime                  | Exported to milliseconds before/after January 1, 1970. |
|TimeSpan                        | timespan                  | Exported as a numeric value, total milliseconds  |
|string (an all other datatypes) | string                    | Exported as-is         |
`ExcelRangeBase.CreateHtmlExporter` and the `ExcelTable.CreateHtmlExporter` methods. The difference between the two is that the `ExcelTable.CreateHtmlExporter` method will also export table styles. To see the Html Export in action, have a look at our [Sample site](https://samples.epplussoftware.com/HtmlExport/). The HTML is designed to separate the HTML and the CSS into separate files.
> **This page has moved.** The current version of this page is at [**https://epplussoftware.com/docs/styling/conditional-formatting/three-color-scale-example/**](https://epplussoftware.com/docs/styling/conditional-formatting/three-color-scale-example/). The EPPlus documentation is no longer updated in this wiki; please use [the EPPlus guides](https://epplussoftware.com/docs/) and update your bookmarks.

Here is a Conditional Formatting example where we add a ThreeColorScale rule. Let's start with how the result will look like:

![CondFormatting2b](Images/CondFormatting2b.png)

Here is how this rule will look like when edited in Excel:

![CondFormatting3a](Images/CondFormatting3a.png)

And here is the code to achieve it with EPPlus:

```csharp
// Add TwoColorScale conditional formatting to visualize temperatures
// ColorTranslator is a utility from System.Drawing.Primitives.
var cfRule = sheet.ConditionalFormatting.AddThreeColorScale(sheet.Cells["B2:G11"]);
cfRule.LowValue.Color = ColorTranslator.FromHtml("#FF63BE7B");
cfRule.MiddleValue.Color = ColorTranslator.FromHtml("#FFFFEB84");
cfRule.MiddleValue.Type = eExcelConditionalFormattingValueObjectType.Percentile;
cfRule.MiddleValue.Value = 50;
cfRule.HighValue.Color = ColorTranslator.FromHtml("#FFF8696B");
```

---

[Back to Conditional Formatting](https://epplussoftware.com/docs/styling/conditional-formatting/)
> **This page has moved.** The current version of this page is at [**https://epplussoftware.com/docs/styling/conditional-formatting/order-in-the-worksheet/**](https://epplussoftware.com/docs/styling/conditional-formatting/order-in-the-worksheet/). The EPPlus documentation is no longer updated in this wiki; please use [the EPPlus guides](https://epplussoftware.com/docs/) and update your bookmarks.

**Occasionally when a worksheet is loaded the order in `ExcelWorksheet.ConditionalFormatting` may be different from the order they were saved in. This is because of how Excel saves the xml and how EPPlus reads it.**

Some conditional formattings types might not be read in the same order as they were saved. This includes (but not limited to) conditional formats referring to an external worksheet, databars, iconsets with custom icons or including 3Stars, 3Triangles or 5Boxes.

Normally this has no larger effect for a user and they can be handled just like any other conditional formatting. But these special cases will always be read in last in `ExcelWorksheet.ConditionalFormatting`. So for example even if `ExcelWorksheet.ConditionalFormatting` has the order { Databar, BeginsWith, EndsWith } when the file is saved. It will be read in from file in order { BeginsWith, EndsWith, Databar } as long as BeginsWith and EndsWith does not refer to any external worksheets.

We therefore recommend to not rely on this order when writing code after reading files but rather use `ExcelConditionFormattingCollection.RulesByPriority(int priority)`, Linq expressions or some other means of reading in your preferred order of conditional formattings if this order matters in your code.

Here is an example on how you can read a specific type of conditional formats without being dependant on the order.

```csharp
var sheet = pck.Workbook.Worksheets[0];
var allBeginsWith = sheet.ConditionalFormatting
                        .Where(x => x.Type == eExcelConditionalFormattingRuleType.BeginsWith)
                        .Select(x => x.As.BeginsWith);
```

### See also

* [Conditional formatting](https://epplussoftware.com/docs/styling/conditional-formatting/)
* [Conditional formatting - priority](https://epplussoftware.com/docs/styling/conditional-formatting/priority/)
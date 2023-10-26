Here is a Conditional Formatting example where we add a Three Icon Set rule. Let's start with how the result will look like:

![CondFormatting5](/Images/CondFormatting5.PNG)

Here is how this rule will look like when edited in Excel:

![CondFormatting4](/Images/CondFormatting4.PNG)

And here is the code to achieve it with EPPlus:
```C#
// Use traffic light icons
var cfRule = sheet.ConditionalFormatting.AddThreeIconSet(sheet.Cells["D7:D13"], eExcelconditionalFormatting3IconsSetType.TrafficLights2);
cfRule.Icon2.Type = eExcelConditionalFormattingValueObjectType.Formula;
cfRule.Icon2.Formula = "$E$2 * ($E$4 +1)";
cfRule.Icon3.Type = eExcelConditionalFormattingValueObjectType.Formula;
cfRule.Icon3.Formula = "$E$3";
```
---

[Back to Conditional Formatting](Conditional-formatting)
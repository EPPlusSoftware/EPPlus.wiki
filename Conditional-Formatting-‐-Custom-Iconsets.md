> **This page has moved.** The current version of this page is at [**https://epplussoftware.com/docs/styling/conditional-formatting/conditional-formatting-custom-iconsets/**](https://epplussoftware.com/docs/styling/conditional-formatting/conditional-formatting-custom-iconsets/). The EPPlus documentation is no longer updated in this wiki; please use [the EPPlus guides](https://epplussoftware.com/docs/) and update your bookmarks.

As of EPPlus 7.0 you can create CustomIconSets with EPPlus.

To do so, try e.g.

```csharp
using (var pck = new ExcelPackage())
{
     var threeIcon = wks.ConditionalFormatting.AddThreeIconSet(new ExcelAddress("A1:A20"), eExcelconditionalFormatting3IconsSetType.Triangles);

     threeIcon.Icon1.CustomIcon = eExcelconditionalFormattingCustomIcon.RedFlag;
     threeIcon.Icon2.CustomIcon = eExcelconditionalFormattingCustomIcon.NoIcon;
     threeIcon.Icon3.CustomIcon = eExcelconditionalFormattingCustomIcon.GrayDownInclineArrow;
}
```

This is also available with FourIcon and FiveIcon sets. The `OfficeOpenXml.ConditionalFormatting.eExcelconditionalFormattingCustomIcon` enum includes an option for all icons available in Excel. Note that Icons in excel are counted from the bottom up when editing a rule. So Icon1 will be lowest when looking in settings. Unless you apply reverse icon order.

Results:

![image](https://github.com/EPPlusSoftware/EPPlus/assets/122265629/9a3ad535-8bd4-4926-bbd1-a2abad9ed583)

![image](https://github.com/EPPlusSoftware/EPPlus/assets/122265629/b0951e26-8753-4a54-b0e7-bd657cd5c711)

---

[Back to Conditional Formatting](https://epplussoftware.com/docs/styling/conditional-formatting/)
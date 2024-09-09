$$\color{#ff4545}\textsf{\Large\{&#9432;}\kern{0.2cm}\normalsize Below only available from Epplus 7.0 onwards}$$
|-----------------------------------------|

As of Epplus 7.0 you can create CustomIconSets with EPPlus

To do so, try e.g.

```C#
using (var pck = new ExcelPackage())
{
     var threeIcon = wks.ConditionalFormatting.AddThreeIconSet(new ExcelAddress("A1:A20"), eExcelconditionalFormatting3IconsSetType.Triangles);

     threeIcon.Icon1.CustomIcon = eExcelconditionalFormattingCustomIcon.RedFlag;
     threeIcon.Icon2.CustomIcon = eExcelconditionalFormattingCustomIcon.NoIcon;
     threeIcon.Icon3.CustomIcon = eExcelconditionalFormattingCustomIcon.GrayDownInclineArrow;
}
```

This is also available with FourIcon and FiveIcon sets. The `OfficeOpenXml.ConditionalFormatting.eExcelconditionalFormattingCustomIcon` enum includes an option for all icons available in Excel. Note that Icons in excel are counted from the bottom up when editing a rule. So Icon1 will be lowest when looking in settings. Unless you apply reverse icon order

Results:

![image](https://github.com/EPPlusSoftware/EPPlus/assets/122265629/9a3ad535-8bd4-4926-bbd1-a2abad9ed583)

![image](https://github.com/EPPlusSoftware/EPPlus/assets/122265629/b0951e26-8753-4a54-b0e7-bd657cd5c711)    


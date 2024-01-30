In Excel you can Freeze or Split the worksheet in separate panes to either freeze columns or rows or divide the worksheet into different view.
To freeze a row/column to fix the the headings you use the `worksheet.View.FreezePanes` method.

## Freeze panes
This sample is taken from Sample 3.4. See [Sample 3.4-C#](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/tree/master/03-Styling/04-Create%20a%20file%20system%20report) or [Sample 3.4-VB](<https://github.com/EPPlusSoftware/EPPlus.Samples.VB/blob/master/03-Styling/04-Create a file system report>) :
```C#
//Headers
ws.Cells["B1"].Value = "Name";
ws.Cells["C1"].Value = "Size";
ws.Cells["D1"].Value = "Created";
ws.Cells["E1"].Value = "Last modified";
ws.Cells["B1:E1"].Style.Font.Bold = true;

ws.View.FreezePanes(2, 1);
```
This example will freeze the panes above and to the left of cell A2 in the worksheet, in this case freezing row one.

![FreezePanes](Images/FreezePanes.PNG)
## Split panes
You can also split the spreadsheet window in two or four panes that are scrollable and resizable. 
EPPlus can to this by using the `worksheet.View.SplitPanes` or `worksheet.View.SplitPanesPixel` methods.
The SplitPanes method will split the window using a row/column input. The SplitPanesPixel method will split the panes using a coordinate in pixels.

This sample will split the windows in two panes after the fourth visible row and the third visible column.
```C#
ws.View.SplitPanes(4, 3);
```
![SplitPanes4_3](Images/SplitPanes4_3.PNG)
If you only want to split horizontally or vertically you set visible row/column to zero.
```C#
ws.View.SplitPanes(4, 0);
```

![SplitPanes4](Images/SplitPanes4_0.PNG)

## See also
- [Sample 3.4 (C#)](https://github.com/EPPlusSoftware/EPPlus.Samples.CSharp/tree/master/03-Styling/04-Create%20a%20file%20system%20report) or [Sample 3.4 (VB)](https://github.com/EPPlusSoftware/EPPlus.Samples.VB/tree/master/03-Styling/04-Create%20a%20file%20system%20report)

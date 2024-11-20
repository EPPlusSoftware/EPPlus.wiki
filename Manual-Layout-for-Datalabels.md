Occasionally you may wish to manually position a data label within a chart.

Take for example the following scenario:

![image](https://github.com/user-attachments/assets/cd1a46b9-ab44-4f88-9718-3dd26494e07f)

A bar chart with stacked columns have values so close together they become difficult to see.
To fix this we can add a manual layout to some or all of our data labels.

In this stacked column chart there is only one stack of columns. 
In this case each column in the stack counts as one "series".
so to move the bottom data label we can do something like this:

```c#
//Get the bar chart from drawings
var bChart = cSheet.Drawings[0].As.Chart.BarChart;

//Get the first Series. AKA the first row of columns.
var genLabel = bChart.Series[0].DataLabel;
//Add a new datalabel, all others will still adhere to the rules of genLabel
var label = genLabel.DataLabels.Add(0);

//Offset the label to 30% of the chartwidth to the left.
label.Layout.ManualLayout.Left = -30;
```
The result looks a little different from what you'd expect:

![image](https://github.com/user-attachments/assets/f24347bf-f8f5-4629-a971-9b031d38db5f)

This is because we have technically created a new datalabel. We can fix this by setting its properties to what we want. In this case:

```c#
label.ShowSeriesName = genLabel.ShowSeriesName;
label.ShowCategory = genLabel.ShowCategory;
label.ShowLegendKey = genLabel.ShowLegendKey;
label.ShowLeaderLines = true;
label.ShowValue = true;
```

Which gives us:

![image](https://github.com/user-attachments/assets/a6d87a0f-3991-429c-a38a-054b51785268)

Now, to apply it to all data labels in the chart we can do something like this:
```c#
public void AddManualLayoutToAll()
{
    //Get the bar chart from drawings
    var bChart = cSheet.Drawings[0].As.Chart.BarChart;

    //Get the first Series. AKA the first stack of columns.
    var genLabel = bChart.Series[0].DataLabel;

    for (int i = 0; i < bChart.Series.Count; i++)
    {
        //Add a new datalabel, all others will still adhere to the rules of genLabel
        var label = bChart.Series[i].DataLabel.DataLabels.Add(0);
    }
}

void CustomAdjustDataLabel(ref ExcelChartDataLabelItem label)
{
    label.Layout.ManualLayout.Left = -30;

    label.ShowSeriesName = false;
    label.ShowCategory = false;
    label.ShowLegendKey = false;
    label.ShowLeaderLines = true;
    label.ShowValue = true;
}
```

Which gives us:

![image](https://github.com/user-attachments/assets/cd410805-2245-4019-b4c2-dd3b2f3488e8)

Now that we've added manual layout to all the datalabels in the chart, let's clean it up so it looks nice:

```c#
public void AddManualLayoutToAll()
{
    //Get the bar chart from drawings
    var bChart = cSheet.Drawings[0].As.Chart.BarChart;

    //Get the first Series. AKA the first row of columns.
    var genLabel = bChart.Series[0].DataLabel;

    //Remove gridlines to see our numbers clearer.
    bChart.XAxis.RemoveGridlines(true, true);
    bChart.YAxis.RemoveGridlines(true, true);

    for (int i = 0; i < bChart.Series.Count; i++)
    {
        //Add a new datalabel, all others will still adhere to the rules of genLabel
        var label = bChart.Series[i].DataLabel.DataLabels.Add(0);
        CustomAdjustDataLabel(ref label);

        //Spacing out clumped up labels
        if (i == 3 || i == 2)
        {
            label.Layout.ManualLayout.Top = 5;
        }
        else if (i == 4)
        {
            label.Layout.ManualLayout.Top = 0;

        }
        else if (i == 5)
        {
            label.Layout.ManualLayout.Top = -5;
        }
    }
}

void CustomAdjustDataLabel(ref ExcelChartDataLabelItem label)
{
    label.Layout.ManualLayout.Left = -30;

    label.ShowSeriesName = false;
    label.ShowCategory = false;
    label.ShowLegendKey = false;
    label.ShowLeaderLines = true;
    label.ShowValue = true;

    //For additional clarity we can fill the background of our datalabel:
    label.Fill.Color = Color.AliceBlue;
}
```

Result:

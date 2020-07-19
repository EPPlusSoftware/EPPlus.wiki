**This method provides an easy way to load data from IEnumerables of .NET classes into a spreadsheet.**

## Basic usage
We can start with the following simple class...

```csharp
public class MyClass
{
    public string Id { get; set; }
    public string Name { get; set; }
    public int Number { get; set; }
}
```

...and a a few instances of it in a List.

```csharp
var items = new List<MyClass>()
{
    new MyClass(){ Id = "123", Name = "Item 1", Number = 3},
    new MyClass(){ Id = "456", Name = "Item 2", Number = 6}
};
```
Now let's create a workbook with a worksheet and add this data into it using the LoadFromCollection method:
```csharp
using (var pck = new ExcelPackage())
{
    var sheet = pck.Workbook.Worksheets.Add("sheet");
    sheet.Cells["C1"].LoadFromCollection(items);
}
```
This will load data into the worksheet, starting at cell C1. C1 will get the value "123", D1 will get the value "Item 1", E1 will get the value 3.

## Print headers
LoadFromCollection has several method signatures and argument number 2 specifies if we should have a row with headers above the data. In this case the headers will have the same values as the names of the class properties, i.e. "Id", "Name" and "Number".

```csharp
sheet.Cells["C1"].LoadFromCollection(items, true);
```
...alternatively:
```csharp
sheet.Cells["C1"].LoadFromCollection(items, c => c.PrintHeaders = true);
```
The headers ("Id", "Name" and "Number") will be written in the range C1:E1 and the data will be written from D1.

## Table style
The third argument - TableStyle - gives you the possibility to style the range as a table.

```csharp
sheet.Cells["C1"].LoadFromCollection(items, true, TableStyles.Dark1);
```
...alternatively:
```csharp
sheet.Cells["C1"].LoadFromCollection(items, c => {
    c.PrintHeaders = true;
    c.TableStyle = TableStyles.Dark1;
});
```
The TableStyles enum gives you over 60 different table styles to pick from!
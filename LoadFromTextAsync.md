Async version of the LoadFromText method.

```csharp
using (var pck = new ExcelPackage())
{
    var sheet = pck.Workbook.Worksheets.Add("sheet");
    var file = new FileInfo("c:\\temp\\my_file.txt");
    await sheet.Cells["C1"].LoadFromTextAsync(file);
}
```
### See also
- See the [LoadFromText](LoadFromText) method for a detailed description.
- [Import data](Import)
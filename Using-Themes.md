EPPlus 5/6 support creating and loading themes - this is done via the `Workbook.ThemeManager`.
A theme can be exported from Excel using the thmx format and then loaded via EPPLus:
```csharp
var thmxFile = new FileInfo("c:\\temp\\integral.thmx");
package.Workbook.ThemeManager.Load(thmxFile);
```
The theme can then be altered via the `ThemeManager.CurrentTheme` property

```C#
//Change the color of the Accent1 theme color.
package.Workbook.ThemeManager.CurrentTheme.ColorScheme.Accent1.SetRgbColor(Color.FromArgb(32, 78, 224));
```
### See also
See [Charts & Themes sample .NET Framework](/EPPlusSoftware/EPPlus.Sample.NetFramework/tree/master/15-ChartsAndThemes) or [Charts & Themes sample .NET Core](/EPPlusSoftware/EPPlus.Sample.NetCore/tree/master/15-ChartsAndThemes). 

Our [web sample 1](https://samples.epplussoftware.com/HtmlExport/ExportTable1) also shows how to change themes on a workbook using exported thmx-files.
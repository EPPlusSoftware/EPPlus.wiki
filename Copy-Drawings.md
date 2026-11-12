> **This page has moved.** The current version of this page is at **[https://epplussoftware.com/docs/charts-and-drawing-objects/copy-drawings/](https://epplussoftware.com/docs/charts-and-drawing-objects/copy-drawings/)**. The EPPlus documentation is no longer updated in this wiki; please use [[the EPPlus guides](https://epplussoftware.com/docs/)](https://epplussoftware.com/docs/) and update your bookmarks.

**EPPlus supports copying of drawings. You can use the copy function in Drawings to make a copy of the drawing to a new destination. The destination can be the same worksheet, another worksheet or even a worksheet in a different workbook.**
```csharp
//Copy the first drawing in worksheet to a destination worksheet on row 5 column 1
worksheet.Drawings[0].Copy(destinationWorksheet, 5, 1);
```
You can supply offsets for row and column as optional parameters

```csharp
//Copy the first drawing in worksheet to a destination worksheet on row 5 column 1
worksheet.Drawings[0].Copy(destinationWorksheet, 5, 1, 15000, 15000);
```
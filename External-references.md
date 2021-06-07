**EPPlus from version 5.7 supports external references via the `Workbook.ExternalReference` collection.
This includes support for using the external workbooks in the formula calculation. By default EPPlus will use the external workbook cache saved with the workbook, but you can also load the external workbook, and use the values directly from another package.**

Version 5.7 supports:
* Formula calculation via the external workbook cache or via loading and calculating the external package directly.
* Updating the external workbook cache (xlsx, xlsm and xlst). 
* Adding references to external workbooks.
* Breaking links to external workbooks.
* Retaining OLE and DDE links (read only).

### Using a package with external links.
For external links to other workbooks Excel normally uses an index between brackets to reference a item in the external references collection.
In a formula this can look something like this:

`ws.Cells["A1:C3"].Formula = "[1]SimpleWorksheet!A1";`

In this example, Cell A1 in worksheet SimpleWorksheet is referenced for the external reference with index 1. 
The external references can be found in the `package.Workbook.ExternalReferences` collection. Index 1 references the first item in the collection (Index 0 references the current workbook). If you have multiple external references in your workbook you prefix the address with the index of that external reference.

```C#
var externalWorkbook=p.Workbook.ExternalReferences[0].As.ExternalWorkbook;
var address = $"'[{externalWorkbook.Index}]Sheet 1'!F38"`
//The first external reference in the collection will have `Index` 1, setting the `address` to '[1]Sheet 1'!F38
```
Note that the Index should be included in the single quotes if the worksheet name contains spaces or other characters that need to be wrapped.
### The External Workbook Cache
...

### Adding a reference to an external workbook
...

### Breaking links
...

### Limitation of external links in EPPlus
...



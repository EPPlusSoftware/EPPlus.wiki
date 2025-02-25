**EPPlus supports adding OLE Objects by accessing `ExcelWorksheet` 's  Drawings property. You can add OLE Objects by supplying a file path or a `Stream`.**

### Example 1 - Adding an Embedded OLE Object
To add an embedded OLE object you use the `AddOleObject` method on the worksheets `Drawings` property. You can use a file path as a `string`, a `FileInfo` object or a `Stream`. Using a `Stream` you will also need to supply a file name and an extension.
```C#
using ExcelPackage package = new ExcelPackage();
var worksheet = package.Workbook.Worksheets.Add("Sheet 1");
//Using a string
var oleObject = worksheet.Drawings.AddOleObject("MyOleObject", @"C:\MyFiles\MyPDF.pdf");

//Using FileInfo
FileInfo fileInfo = new FileInfo(@"C:\MyFiles\MyPDF.pdf");
var oleObject = worksheet.Drawings.AddOleObject("MyOleObject", fileInfo);

//Using a Stream
using (FileStream fileStream = new FileStream(@"C:\MyFiles\MyPDF.pdf", FileMode.Open, FileAccess.Read))
{
    var oleObject = worksheet.Drawings.AddOleObject("MyPdf", fileStream, "MyPDF", ".pdf");
}
```

### Example 2 - Add a Linked OLE Object
Instead of embedding an object into the worksheet, EPPlus also supports linking to an object. Use `AddOleObject` method on the worksheets `Drawing` property. You need to supply a filepath as a string and true as the LinkToFile argument.
```C#
using ExcelPackage package = new ExcelPackage();
var worksheet = package.Workbook.Worksheets.Add("Sheet 1");
var oleObject = worksheet.Drawings.AddOleObject("MyLinkedObject", @"C:\MyFiles\MyPDF.pdf", true);
```
### `ExcelOleObjectParameters`
- `bool LinkToFile` - **Optional:** If true the file will be linked.
- `bool DisplayAsIcon` - **Optional:** If true the drawings will be displayed as an icon.
- `string ProgId` - Set custom ProgId for the OLE Object
- `string Extension` - The file extension.

### Read existing OLE Objects
You can access exsisting OLE Objects by using the `Drawings` property on the worksheet. You can use the name or the index to get the `ExcelOleObject`.
```C#
using ExcelPackage package = new ExcelPackage();
var worksheet = package.Workbook.Worksheets[0];
var MyTextFile = worksheet.Drawings["MyTextFile"];
```

### Copy OLE Objects
As with any other `Drawing` you can make a copy of the OLE Object. Use the `Copy` method on the drawing and supply the target worksheet and position. Offsets in row and column are optional parameters.
```C#
var MyTextFile = worksheet.Drawings["MyTextFile"];
MyTextFile.Copy(AnotherWorksheet, 5, 1);
```
### `Copy` arguments
`Copy` accepts the following arguments:
- `ExcelWorksheet worksheet` - The target worksheet to copy the object to.
- `int row` - The row position for the object copy.
- `int col` - The column position for the object copy.
- `int rowOffset` - **Optional:** The row offset.
- `int colOffset` - **Optional:** The column offset.

### Remove an OLE Object
You can remove an OLE from a worksheet via the `Drawings.Remove` method. You can supply the OLE Object, name or its index in the `Drawings` collection.
```C#
//Using the object to remove
var MyTextFile = worksheet.Drawings["MyTextFile"];
worksheet.Drawings.Remove(MyTextFile);

//Using the index to remove
worksheet.Drawings.Remove(0);

//Using the name to remove
worksheet.Drawings.Remove("MyTextFile");
```

### Custom Icon
You can use a custom icon for OLE Objects by passing an image to the `Add` method. You can use a `string`, `FileInfo` or `Stream`. Supported formats are .BMP and .EMF. Note that Microsoft Excel will override the icon. To stop this set the `displayAsIcon` property to true.

```C#
using ExcelPackage package = new ExcelPackage();
var worksheet = package.Workbook.Worksheets.Add("Sheet 1");
//Using a string
var oleObject = worksheet.Drawings.AddOleObject("MyOleObject", @"C:\MyFiles\MyPDF.pdf", false, true, @"C:\MyFiles\MyIcon.bmp");

//Using FileInfo
FileInfo fileInfo = new FileInfo(@"C:\MyFiles\MyPDF.pdf");
FileInfo iconImage = new FileInfo(@"C:\MyFiles\MyIcon.bmp");
var oleObject = worksheet.Drawings.AddOleObject("MyOleObject", fileInfo, false, true, iconImage);

//Using a Stream
using (FileStream fileStream = new FileStream(@"C:\MyFiles\MyPDF.pdf", FileMode.Open, FileAccess.Read))
{
    using (FileStream iconStream = new FileStream(@"C:\MyFiles\MyIcon.bmp", FileMode.Open, FileAccess.Read))
    {
        var oleObject = worksheet.Drawings.AddOleObject("MyPdf", fileStream, "MyPDF", ".pdf", true, iconStream);
    }
}
```

### Extract file from OLE Object.
You can extract the contents of an OLE object using `oleObject.GetEmbeddedObjectBytes()` method. This method returns the embedded file as a byte array. This only works on embedded OLE objects and linked OLE objects will return null.

```C#
//Get the OLE Object
var myOleObject = worksheet.Drawings["0"] as ExcelOleObject;
//Get the byte array.
var oleBytes = myOleObject.GetEmbeddedObjectBytes();
//Save the byte array to a file.
File.WriteAllBytes("myFile.pdf", oleBytes);
```

### Notes
- When opening a workbook with an OLE object added with EPPlus in Excel and the DisplayAsIcon property is set to false. The Ole Object will be displayed as an icon until you open the OLE object inside Excel. This is due to limitations in EPPlus how we create the image representing the OLE Object.
- EPPlus has a max file size of 2GB for embedded OLE objects. Larger files will throw an exception.

## See also
External Links
Sample 5.6 (C#)

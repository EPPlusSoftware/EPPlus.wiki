**EPPlus supports Creating, Reading and Writing VBA. Execution/Interpretation of VBA code is not supported. Remember that the package must be saved with the extension `xlsm`.** 

A VBA project is created by the `CreateVBAProject()` method of the ExcelWorkbook class. This enables you to write VBA code to the project as shown in [Sample 21-.NET Framework](/EPPlusSoftware/EPPlus.Sample.NetFramework/tree/master/21-VBA) or [Sample 21-.NET Core](/EPPlusSoftware/EPPlus.Sample.NetCore/tree/master/21-VBA).
```C#
        private static void VBASample1(DirectoryInfo outputDir)
        {
            ExcelPackage pck = new ExcelPackage();
            //Add a worksheet.
            var ws=pck.Workbook.Worksheets.Add("VBA Sample");
            ws.Drawings.AddShape("VBASampleRect", eShapeStyle.RoundRect);            
            //Create a vba project             
            pck.Workbook.CreateVBAProject();
            //Now add some code to update the text of the shape...
            var sb = new StringBuilder();
            sb.AppendLine("Private Sub Workbook_Open()");
            sb.AppendLine("    [VBA Sample].Shapes(\"VBASampleRect\").TextEffect.Text = \"This text is set from VBA!\"");
            sb.AppendLine("End Sub");
            pck.Workbook.CodeModule.Code = sb.ToString();            

            //And Save as xlsm
            pck.SaveAs(new FileInfo(outputDir.FullName + @"\sample15-1.xlsm"));
        }
```

### Add a code module
Here is an example where we add a code module with a method that adds a BubbleChart with VBA to an existing VBA project in the workbook.
```C#
var sb = new StringBuilder();

sb.AppendLine("Public Sub CreateBubbleChart()");
sb.AppendLine("Dim co As ChartObject");
sb.AppendLine("Set co = Inventory.ChartObjects.Add(10, 100, 400, 200)");
sb.AppendLine("co.Chart.SetSourceData Source:=Range(\"'Inventory'!$B$1:$E$5\")");
sb.AppendLine("co.Chart.ChartType = xlBubble3DEffect         'Add a bubblechart");
sb.AppendLine("End Sub");

//Create a new module and set the code
var module = pck.Workbook.VbaProject.Modules.AddModule("MyBubbleChartModule");
module.Code = sb.ToString();
```
### Sign your VBA code
You can also sign your VBA code with a code signing certificate, see below. When you set the `VbaProject.Signature.Certificate` property, the digital signature will be created when the workbook is saved.
```C#
X509Store store = new X509Store(StoreLocation.CurrentUser);
store.Open(OpenFlags.ReadOnly);   
foreach (var cert in store.Certificates)
{
   if (cert.HasPrivateKey && cert.NotBefore <= DateTime.Today && cert.NotAfter >= DateTime.Today)
   {
      pck.Workbook.VbaProject.Signature.Certificate = cert;
      break;
   }
}
```
## Sample code
We have made a sample that implements a BattleShip game using VBA. This sample contains some more details on how to work with VBA via EPPlus.
See Sample 21 for [.NET Core](https://github.com/EPPlusSoftware/EPPlus.Sample.NetCore/tree/master/21-VBA) or [.NET Framework](https://github.com/EPPlusSoftware/EPPlus.Sample.NetFramework/tree/master/21-VBA)
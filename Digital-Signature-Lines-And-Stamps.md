## Introduction

In addition to [Digital Signatures](https://github.com/EPPlusSoftware/EPPlus/wiki/Digital-Signatures) Epplus also supports all types of digital signature lines that Excel supports. Including 'Signature Line Stamps'.

A digital signature line is a visual representation (in this case vml drawing) within a worksheet of a digital signature. These need not be signed immediately but can be signed by someone opening the file and double-clicking it.
Once signed they may look like this for example:

![SignatureLineExamples](https://github.com/user-attachments/assets/14861007-2c09-45a5-a06a-298fd2d47c3b)

_Examples of signed digital signatures. The top two are digital signatures and the bottom drawing is a signature line stamp_

## Creating a Digital Signature in Epplus

To create the most simple version of a signature line in Epplus you can do something like this:
```c#
using (var pck = new ExcelPackage(pck.SaveAs(@"C:\temp\DigitalSignatureLineSimple.xlsx")
{
    var wb = pck.Workbook;
    var ws = wb.Worksheets.Add("SignatureLinesEmpty");

    //From a worksheet you can create a signatureline
    //A visual representation via a vmldrawing object for signing.
    var signatureLine = ws.AddSignatureLine();

    //If opened in Excel someone can now double-click and sign this signatureline.
    pck.Save();
}
```
Result:

![EmptySignatureLine](https://github.com/user-attachments/assets/ef3ae459-784e-49cc-a94b-6f4ce9ee4a3e)

## Removing dependence on System.Drawing.Common
In EPPlus 6 all public interfaces referencing to System.Drawing.Common has been removed. The reason for this is that Microsoft has depricated System.Drawing.Common on all non-Windows platforms. To replace this System.Drawing.Common we have implemented native code to handle images the different image formats and text measuring. 
The following methods and properties have been removed or changed:
* ExcelDrawings.AddPicture(string, Image) - Has been removed. Use other overloads.
* ExcelDrawings.AddPicture(string, Image, Uri) - Has been removed. Use other overloads.
* ExcelDrawings.AddPictureAsync(string, Image) - Has been removed. Use other overloads.
* ExcelDrawings.AddPictureAsync(string, Image, Uri) - Has been removed.
* ExcelPicture.ImageFormat - Has been removed. Use other overloads.
* ExcelBackgroundImage.Image - Property has changed data type to ExcelImage. See description on ExcelImage below.
* ExcelDrawingBlipFill.Image - Property has changed data type to ExcelImage. See description on ExcelImage below.
* ExcelDrawingBlipFill.ImageFormat  - Has been removed. Use ExcelImage.Type instead.
* ExcelDrawingBlipFill.AddImage(Image) - Has been removed.
* ExcelVmlDrawingPicture.Image - Property has changed data type to ExcelImage. See description on ExcelImage below.
* ExcelVmlDrawingPicture.InsertPicture - Has been removed.
* ExcelVmlDrawingPictureFill.Image - Property has changed data type to ExcelImage. See description on ExcelImage below.
* ExcelFont.SetFromFont(Font) - Has been replaced with new signature. 
* ExcelTextFont.SetFromFont(Font) - Has been replaced with new signature. 
* ExcelFontXml.SetFromFont(Font) - Has been replaced with new signature. 

## The `ExcelImage` class
The `ExcelImage` class replaces all System.Drawing.Common.Image properties. 
|Properties|Description
| ----------- | ----------- |
| ImageBytes  | The image as a byte-array                                    |
| Type        | The type of image, for example jpg, gif or svg               |
| Bounds      | The bound and resolution of the image                        |
------
|Methods|Description
| ----------- | ----------- |
| SetImage(string)    | Sets the image from a file path             |
| SetImage(FileInfo)  | Sets the image from a FileInfo object    |
| SetImage(byte[], ePictureType)  | Sets the image from a byte array    |
| SetImage(Stream, ePictureType)  | Sets the image from a stream    |
| SetImageAsync(string)    | Sets the image from a file path             |
| SetImageAsync(FileInfo)  | Sets the image from a FileInfo object    |
| SetImageAsync(Stream, ePictureType)  | Sets the image from a stream    |

Supported Image Formats
The internal image handler supports the following image formats:
* Bmp
* Jpeg
* Gif
* Png
* Tif
* Ico
* Svg
* WebP
* Wmf/Wmz
* Emf/Wmz


> **This page has moved.** The current version of this page is at [**https://epplussoftware.com/docs/worksheet-and-ranges/data-validation/properties/**](https://epplussoftware.com/docs/worksheet-and-ranges/data-validation/properties/). The EPPlus documentation is no longer updated in this wiki; please use [the EPPlus guides](https://epplussoftware.com/docs/) and update your bookmarks.

# Summary

**On this page we bring up a few aspects of adding DataValidations that might be good to know or might seem unexpected at first and explain the function of the base properties.**

**Screenshots in this article are from version 2301 build 16.0 of Excel in Office 365 and were taken in 2023.**

# Properties

## UID

Each Validation created with EPPlus has a unique ID number attached to it.

## Address

The cell or range the DataValidation has been applied to.

## ValidationType

An enum defining what type the current validation is.

ValidationType represents this field in Excel:

![image](https://user-images.githubusercontent.com/122265629/219050914-d38258b2-7d1b-450b-81e7-7c4ff6bd96ce.png)

## ErrorStyle

Enum to define type of error to show if input is invalid.

Represents this menu in Excel:

![image](https://user-images.githubusercontent.com/122265629/219044242-bf4b4a9f-1929-4333-ae62-f3a703be2a65.png)

## Booleans

Each data validation contains a few boolean properties:

* `ShowErrorMessage`
* `ShowPrompt`
* `Allowblank`
* `IsStale`

### ShowErrorMessage

Notably the data validation will not stop faulty inputs if `ShowErrorMessage` is false. It is false by default so in most cases you'll want to set it to true even if you don't specify a unique error message.

`ShowErrorMessage` represents this checkbox in Excel:

![image](https://user-images.githubusercontent.com/122265629/219044727-c1ac3189-8f9d-4861-8fa2-7e39c1965a09.png)

### ShowPrompt

`ShowPrompt` defines whether the tooltip prompt shows when the cell is selected.

It represents this checkbox in Excel:

![image](https://user-images.githubusercontent.com/122265629/219045046-74272a19-5101-493d-99f5-3e5832fe0e5d.png)

### AllowBlank

`AllowBlank` lets you not fill in formulas when true even if the validation will not work with empty fields. Can be used to avoid compilation errors when performing certain unit tests where only some properties of the validation are relevant for example.

It represents this checkbox in Excel:

![image](https://user-images.githubusercontent.com/122265629/219045656-747fe8a5-0610-437a-bfa7-09533877ff5e.png)

### IsStale

_NB! This property is deprecated from EPPlus 6.2 (which has a new implementation of Data Validations)._

`IsStale` indicates whether this validation instance [is Stale](https://epplussoftware.com/docs/worksheet-and-ranges/data-validation/exceptions/).

### HideDropDown

In addition, `ExcelDataValidationList` contains a boolean for showing the dropdown menu or not called `HideDropDown`.

![image](https://user-images.githubusercontent.com/122265629/219047657-a3bf1bd6-3801-4620-905d-0d9cf323efd2.png)

# Input and Error Messages

`PromptTitle`, `Prompt`, `ErrorTitle` and `Error` are all string values for tooltips or error messages in Excel respectively.

`PromptTitle` and `Prompt` represent this field in Excel:

![image](https://user-images.githubusercontent.com/122265629/219048531-72c231c2-5c8a-4a30-bc6a-706d1feb03c9.png)

While `ErrorTitle` and `Error` represent this:

![image](https://user-images.githubusercontent.com/122265629/219048968-ea6fa8eb-4010-49aa-a2f1-f4a9c4ac31e4.png)

## As

Data validations read from a workbook are always returned as `ExcelDataValidation` instances. Use the `As` property to cast a data validation to its specialized type.

## Formula

Every data validation (except the `AnyDataValidation` type) has one or two `Formula` properties.
Each formula has either `.Value`, `.ExcelFormula` or both.

`Value` is a typed value which is different for each type of validation: for `ExcelDataValidationInteger` it's an `int`, for `ExcelDataValidationDateTime` it's a `DateTime`, and so on.

`ExcelFormula` however is always a string and is meant to represent choosing cell ranges (especially with the List data validation) or to simply input an `ExcelFormula` like `ISNUMBER(A1)` for a custom formula for example.

`Formula` and `Formula2` represent the following fields in Excel:

![image](https://user-images.githubusercontent.com/122265629/219049605-de06708e-ac9e-45b6-9b46-79c3306d5715.png)

## Operator

Enum that defines the basis of comparison for the validation (`between`, `greaterThan`, `lessThan`, etc.).

Represented by this field in Excel:

![image](https://user-images.githubusercontent.com/122265629/219052224-5c0dcb2d-1966-43e0-97e2-801bb729ae8f.png)

### See also

* [Data validation](https://epplussoftware.com/docs/worksheet-and-ranges/data-validation/)
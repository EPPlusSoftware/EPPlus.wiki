**EPPlus 7 has a new calculation engine with improved performance and many new features/capabilities. The most notable features includes support for arrayformulas/dynamic arrayformulas/spillover and support for several new functions that depends on this functionality. We have also improved the support for handling of complex addresses and usage of operators with ranges/addresses.**

## New functions supported
XMATCH, XLOOKUP, FREQUENCY, FILTER, TRANSPOSE, HSTACK, VSTACK, TAKE, DROP, SINGLE, SORT, SORTBY, UNIQUE, ANCHORARRAY, CHOOSECOLS, CHOOSEROWS, EXPAND, RANDARRAY, SEQUENCE, TOCOL, TOROW

## Improved handling of addresses/ranges
The new calculation engine supports:
- The intersect operator (space)
- Addresses with multiple colon operators
- Operators in combination with addresses/ranges. For example "A1:A3 + B1:B3 - 1"
- Improved support for using functions in addresses.

## Legacy array formulas
EPPlus now supports calculation of legacy array formulas, see example below:
```csharp
sheet.Cells["A1"].Value = 1;
sheet.Cells["A2"].Value = 2;
sheet.Cells["A3"].Value = 3;

sheet.Cells["A4:C4"].CreateArrayFormula("TRANSPOSE(A1:A3)");
sheet.Calculate();
// A4:C4 will now contain 1, 2, 3
```
## Dynamic array formulas
EPPlus now supports calculation of dyncamic array formulas, see example below:
```csharp
sheet.Cells["A1"].Value = 1;
sheet.Cells["A2"].Value = 2;
sheet.Cells["A3"].Value = 3;
sheet.Cells["A5"].Formula = "A1:A3 > 1";
sheet.Calculate();
// A5:A6 will now contain 2 and 3
```
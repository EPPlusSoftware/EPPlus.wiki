### Breaking Change From EPPlus 7.0
#### ExcelFunction class
The formula parser has changed significantly in EPPlus 7, requiring all custom functions that are inherited from the `ExcelFunction` class to be reviewed. The `ExcelFunction` class now exposes new properties used to handle array results and condition behaviour.
* `NamespacePrefix` - If the function requires a prefix when saved, for example "_xlfn." or "_xlfn._xlws."
* `HasNormalArguments` A Boolean indicating if the formula only has normal arguments. If false, the `GetParameterInfo` method must be implemented. The default is true.
* `ReturnsReference` - If true the function can return a reference to a range. Use the `CreateAddressResult` to return the result with a reference. Returning a reference will cause the dependency chain to check the address and will allow the colon operator to be used with the function.
* `IsVolatile` - If the function returns a different result when called with the same parameters. Functions having this property set to true will not be cached. The default is false.
* `ArrayBehaviour` - If the function allows arrays as input in a parameter, resulting in an array output. Also see the `ConfigureArrayBehaviour` method.
#### Methods
* `CreateAddressResult`  - Returns the result with a reference to a range.
* `CreateDynamicArrayResult` - The result should be treated as a dynamic array.
* `ConfigureArrayBehaviour` - Configures how the function handles arrays as parameters. Also see the `ArrayBehaviour` property.
#### Tokenizer, Expressions and Compile Result
* The source code tokenizer now tokenizes in more detail, tokenizing addresses. 
* The expression handling is totally rewritten and now uses [Reverse Polish Notation](https://en.wikipedia.org/wiki/Reverse_Polish_notation) instead of an expression tree. This change affects internal classes only.
Misspelled property `ExcelIgnoreError.CalculatedColumm` has been renamed `CalculatedColumn`
* The `CompileResult` class has moved to a new namespace: `OfficeOpenXml.FormulaParsing.FormulaExpressions`
* The `FunctionCompilerFactory` class has changed visibility from public to internal.
* The abstract `FunctionCompiler` class has changed. The `ParsingContext` parameter has moved from the constructor and is now an argument to the 
`Compile` method instead.
* The `SetGraphBuilder`and `SetExpressionCompiler` methods has been removed from the `ParsingConfiguration` class.
* Adding defined names referencing addresses will now be added as fixed addresses (i.e $A$1), unless the `allowRelativeAddress` parameter of the `ExcelNamedRangeCollection.Add` method is set to true.
#### ConditionalFormatting
* Updating ConditionalFormatting via the XML DOM will not work as read and write is performed on load/save.
* The base class `ConditionalFormattingRule` and all derived classes no longer contain the Node property.

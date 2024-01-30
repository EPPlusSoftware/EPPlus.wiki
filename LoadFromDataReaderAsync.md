Async version of the LoadFromDataReader method.

```csharp
var filledRange = await sheet.Cells["A1"].LoadFromDataReaderAsync(sqlReader, true, TableStyles.Dark1);
```

See the [LoadFromDataReader ](LoadFromDataReader ) method for a detailed description.
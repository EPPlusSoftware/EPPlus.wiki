EPPlus from version 8.3 supports adding, modifying and removing external connections. EPPlus supports adding most types of connections including Text, Database, OLAP, Web and Power Query connections. Connections can be connected to Query Tables or as Pivot Table Sources. Please note that EPPlus do not execute the queries and depends on the Spreadsheet program to do so.

### Adding a connection.
To add a connection to a workbook you use the `Connections.Add` method.  
Below we add an OLEDB connection, using the AddDatabase method. Use this method to add OleDB or ODBC connection. 
```C#
var connectionString = $"provider=Microsoft.ACE.OLEDB.12.0;data source=C:\\MyCsvFolder\\;extended properties=\"text;HDR=Yes;FMT=Delimited\"";
var c = p.Workbook.Connections.AddDatabase("OleDbConnection1", connectionString);
c.DatabaseProperties.CommandType = eCommandType.SqlStatement;
c.DatabaseProperties.Command = "select * from [Sample9-1.txt]";
```

Adding a Power Query connection.
EPPlus 8.3 also supports adding power query connections.  
A power query connection is an OLEDB connection that decribes the query using a M formula.
Excel uses power query for most of its query created in the data wizards.  

```C#
// Setup the connectionstring for power query. It uses the Microsoft.Mashup.OleDb.1 provider.  
// The Location property should contain the object in the M-formula.  
var connectionString = "Provider=Microsoft.Mashup.OleDb.1;Data Source=$Workbook$;Location=\"Table 2\";Extended Properties=\"\"";

var csvFile = FileUtil.GetFileInfo("09-Connections and QueryTables", "Sample9-1.txt");
//The M formula. EPPlus do not validate this formula, so make sure you set it up correctly.  
//A good way of getting your formulas is to create the query in Excel and then open the file with EPPlus 
//to extract the formula from the Workbook.PowerQuerySettings.Formulas property or getting it from the advanced Power Query editor in Excel.
//Please note that the M-Formulas supplied to The AddPowerQuery method should not contain the Section1 declaration.
var mFormula = "shared #\"Table 2\" = let\r\n    Source = Csv.Document(File.Contents(\"" + csvFile + "\"),[Delimiter=\",\", Columns=7, QuoteStyle=QuoteStyle.None]),\r\n    #\"Promoted Headers\" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),\r\n    #\"Changed Type\" = Table.TransformColumnTypes(#\"Promoted Headers\",{{\"Period\", type date}, {\"Europe\", type number}, {\"Africa\", type number}, {\"Asia\", type number}, {\"North America\", type number}, {\"South America\", type number}, {\"Austraila\", type number}}, \"en-US\")\r\nin\r\n    #\"Changed Type\";";

var dbConn = p.Workbook.Connections.AddPowerQuery("PowerQueryTextConnection", connectionString, mFormula);
//The table in the Select command should be the power query object.
dbConn.DatabaseProperties.Command = "SELECT * FROM [Table 2]";
```
Power query formulas are stored separately in the `PowerQuerySettings.Formulas` property of the Workbook object. These setting contain additional settings for the powershell connection like permissions and meta data. Power Query settings are stored in the CustomXml under the DataMashup namespace as a base 64 encoded string inside the package.
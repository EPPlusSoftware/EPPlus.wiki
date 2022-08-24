**Some properties that controls how EPPlus behaves can be configured via different ways of configuration. This can be done via configuration files, environment variables or via code.**

### Configurable properties

|Name | Default value|Description |Via config file| Via environment variable| Via code|
|--- |---  |---|--- |---  |---|
|LicenseContext |No default value, must be set.| Indicates if EPPlus runs in a commercial or noncommercial context. Value must either be `Commercial` or `Noncommercial`|x|x|x|
|JsonConfigBasePath|Current directory of the hosting app|Path to the folder where the json config file is.|||x|
|JsonConfigFileName|appsettings.json|File name of the json config file.|||x|
|SuppressInitializationExceptions|false|The default behaviour of EPPlus is that Exceptions occurring during intialization (in the ExcelPackage constructor) are not caught by EPPlus. If this variable is set to true, these Exceptions will be caught and logged.|||x|

### The `ExcelPackage.Configure` method
A static method that should be called before the ExcelPackage constructor is called for the first time. With this method you can specify the location and name of the json configuration file. You can also configure EPPlus to catch Exceptions that are thrown if this file cannot be found or if your process doesn't have previlegies to access the filesystem or environment variables.

Example:

```csharp
ExcelPackage.Configure(x => { 
    x.SuppressInitializationExceptions = true;
    x.JsonConfigFileName = "myappsettings.json";
    x.JsonConfigBasePath = "c:\\config";
});
```
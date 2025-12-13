#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.IO](IdleOfTheAgesRuntime.IO 'IdleOfTheAgesRuntime\.IO').[FileLoader](FileLoader 'IdleOfTheAgesRuntime\.IO\.FileLoader')

## FileLoader\.RegisterFile\(string, string, string, bool\) Method

Registers a file to the file loader\.

```csharp
public IdleOfTheAgesLib.Result RegisterFile(string category, string identifier, string path, bool cacheFile=false);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.IO.FileLoader.RegisterFile(string,string,string,bool).category'></a>

`category` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The category the file belongs to\.

<a name='IdleOfTheAgesRuntime.IO.FileLoader.RegisterFile(string,string,string,bool).identifier'></a>

`identifier` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier for the file\.

<a name='IdleOfTheAgesRuntime.IO.FileLoader.RegisterFile(string,string,string,bool).path'></a>

`path` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The path to the file\.

<a name='IdleOfTheAgesRuntime.IO.FileLoader.RegisterFile(string,string,string,bool).cacheFile'></a>

`cacheFile` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

If [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool'), immediately reads and caches the file contents\.

Implements [RegisterFile\(string, string, string, bool\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.io.ifileloader.registerfile#idleoftheageslib-io-ifileloader-registerfile(system-string-system-string-system-string-system-boolean) 'IdleOfTheAgesLib\.IO\.IFileLoader\.RegisterFile\(System\.String,System\.String,System\.String,System\.Boolean\)')

#### Returns
[IdleOfTheAgesLib\.Result](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result 'IdleOfTheAgesLib\.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the file was succesfully cached, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if something went wrong\.
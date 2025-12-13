#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.IO](IdleOfTheAgesLib.IO 'IdleOfTheAgesLib\.IO').[IFileLoader](IFileLoader 'IdleOfTheAgesLib\.IO\.IFileLoader')

## IFileLoader\.RegisterFile\(string, string, string, bool\) Method

Registers a file to the file loader\.

```csharp
IdleOfTheAgesLib.Result RegisterFile(string category, string identifier, string path, bool cacheFile=false);
```
#### Parameters

<a name='IdleOfTheAgesLib.IO.IFileLoader.RegisterFile(string,string,string,bool).category'></a>

`category` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The category the file belongs to\.

<a name='IdleOfTheAgesLib.IO.IFileLoader.RegisterFile(string,string,string,bool).identifier'></a>

`identifier` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier for the file\.

<a name='IdleOfTheAgesLib.IO.IFileLoader.RegisterFile(string,string,string,bool).path'></a>

`path` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The path to the file\.

<a name='IdleOfTheAgesLib.IO.IFileLoader.RegisterFile(string,string,string,bool).cacheFile'></a>

`cacheFile` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

If [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool'), immediately reads and caches the file contents\.

#### Returns
[Result](Result 'IdleOfTheAgesLib\.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if the file was succesfully cached, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs\.microsoft\.com/en\-us/dotnet/csharp/language\-reference/builtin\-types/bool') if something went wrong\.
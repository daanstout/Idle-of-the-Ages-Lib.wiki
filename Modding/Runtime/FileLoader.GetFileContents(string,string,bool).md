#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime\.IO](IdleOfTheAgesRuntime.IO 'IdleOfTheAgesRuntime\.IO').[FileLoader](FileLoader 'IdleOfTheAgesRuntime\.IO\.FileLoader')

## FileLoader\.GetFileContents\(string, string, bool\) Method

Reads the contents of a registered file\.

```csharp
public IdleOfTheAgesLib.Result<string> GetFileContents(string category, string identifier, bool cacheFile=false);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.IO.FileLoader.GetFileContents(string,string,bool).category'></a>

`category` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The category the file belongs to\.

<a name='IdleOfTheAgesRuntime.IO.FileLoader.GetFileContents(string,string,bool).identifier'></a>

`identifier` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier for the file\.

<a name='IdleOfTheAgesRuntime.IO.FileLoader.GetFileContents(string,string,bool).cacheFile'></a>

`cacheFile` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether to cache the file for faster lookup next time\.

Implements [GetFileContents\(string, string, bool\)](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.io.ifileloader.getfilecontents#idleoftheageslib-io-ifileloader-getfilecontents(system-string-system-string-system-boolean) 'IdleOfTheAgesLib\.IO\.IFileLoader\.GetFileContents\(System\.String,System\.String,System\.Boolean\)')

#### Returns
[IdleOfTheAgesLib\.Result&lt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/idleoftheageslib.result-1 'IdleOfTheAgesLib\.Result\`1')  
The contents of the requested file\.
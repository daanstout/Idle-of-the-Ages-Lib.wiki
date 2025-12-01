#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.IO](IdleOfTheAgesRuntime.IO 'IdleOfTheAgesRuntime.IO').[FileLoader](FileLoader 'IdleOfTheAgesRuntime.IO.FileLoader')

## FileLoader.GetFileContents(string, string, bool) Method

Reads the contents of a registered file.

```csharp
public IdleOfTheAgesLib.Result<string> GetFileContents(string category, string identifier, bool cacheFile=false);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.IO.FileLoader.GetFileContents(string,string,bool).category'></a>

`category` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The category the file belongs to.

<a name='IdleOfTheAgesRuntime.IO.FileLoader.GetFileContents(string,string,bool).identifier'></a>

`identifier` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The identifier for the file.

<a name='IdleOfTheAgesRuntime.IO.FileLoader.GetFileContents(string,string,bool).cacheFile'></a>

`cacheFile` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Whether to cache the file for faster lookup next time.

Implements [GetFileContents(string, string, bool)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.IO.IFileLoader.GetFileContents#IdleOfTheAgesLib_IO_IFileLoader_GetFileContents_System_String,System_String,System_Boolean_ 'IdleOfTheAgesLib.IO.IFileLoader.GetFileContents(System.String,System.String,System.Boolean)')

#### Returns
[IdleOfTheAgesLib.Result&lt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')  
The contents of the requested file.
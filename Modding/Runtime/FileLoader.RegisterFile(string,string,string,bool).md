#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.IO](IdleOfTheAgesRuntime.IO 'IdleOfTheAgesRuntime.IO').[FileLoader](FileLoader 'IdleOfTheAgesRuntime.IO.FileLoader')

## FileLoader.RegisterFile(string, string, string, bool) Method

Registers a file to the file loader.

```csharp
public IdleOfTheAgesLib.Result RegisterFile(string category, string identifier, string path, bool cacheFile=false);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.IO.FileLoader.RegisterFile(string,string,string,bool).category'></a>

`category` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The category the file belongs to.

<a name='IdleOfTheAgesRuntime.IO.FileLoader.RegisterFile(string,string,string,bool).identifier'></a>

`identifier` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The identifier for the file.

<a name='IdleOfTheAgesRuntime.IO.FileLoader.RegisterFile(string,string,string,bool).path'></a>

`path` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The path to the file.

<a name='IdleOfTheAgesRuntime.IO.FileLoader.RegisterFile(string,string,string,bool).cacheFile'></a>

`cacheFile` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

If [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool'), immediately reads and caches the file contents.

Implements [RegisterFile(string, string, string, bool)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.IO.IFileLoader.RegisterFile#IdleOfTheAgesLib_IO_IFileLoader_RegisterFile_System_String,System_String,System_String,System_Boolean_ 'IdleOfTheAgesLib.IO.IFileLoader.RegisterFile(System.String,System.String,System.String,System.Boolean)')

#### Returns
[IdleOfTheAgesLib.Result](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the file was succesfully cached, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if something went wrong.
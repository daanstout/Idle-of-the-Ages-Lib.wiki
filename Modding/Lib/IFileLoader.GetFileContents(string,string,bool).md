#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.IO](IdleOfTheAgesLib.IO 'IdleOfTheAgesLib\.IO').[IFileLoader](IFileLoader 'IdleOfTheAgesLib\.IO\.IFileLoader')

## IFileLoader\.GetFileContents\(string, string, bool\) Method

Reads the contents of a registered file\.

```csharp
IdleOfTheAgesLib.Result<string> GetFileContents(string category, string identifier, bool cacheFile=false);
```
#### Parameters

<a name='IdleOfTheAgesLib.IO.IFileLoader.GetFileContents(string,string,bool).category'></a>

`category` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The category the file belongs to\.

<a name='IdleOfTheAgesLib.IO.IFileLoader.GetFileContents(string,string,bool).identifier'></a>

`identifier` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier for the file\.

<a name='IdleOfTheAgesLib.IO.IFileLoader.GetFileContents(string,string,bool).cacheFile'></a>

`cacheFile` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether to cache the file for faster lookup next time\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
The contents of the requested file\.
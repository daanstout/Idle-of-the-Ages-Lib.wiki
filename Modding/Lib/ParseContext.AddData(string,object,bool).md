#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Parsing.Models](IdleOfTheAgesLib.UI.Parsing.Models 'IdleOfTheAgesLib.UI.Parsing.Models').[ParseContext](ParseContext 'IdleOfTheAgesLib.UI.Parsing.Models.ParseContext')

## ParseContext.AddData(string, object, bool) Method

Adds data to the parsing that can be used elsewhere.

```csharp
public IdleOfTheAgesLib.Result AddData(string key, object data, bool overwriteExisting=false);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Parsing.Models.ParseContext.AddData(string,object,bool).key'></a>

`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The key of the context.

<a name='IdleOfTheAgesLib.UI.Parsing.Models.ParseContext.AddData(string,object,bool).data'></a>

`data` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')

The data to keep.

<a name='IdleOfTheAgesLib.UI.Parsing.Models.ParseContext.AddData(string,object,bool).overwriteExisting'></a>

`overwriteExisting` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

If [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool'), if the [key](ParseContext.AddData(string,object,bool)#IdleOfTheAgesLib.UI.Parsing.Models.ParseContext.AddData(string,object,bool).key 'IdleOfTheAgesLib.UI.Parsing.Models.ParseContext.AddData(string, object, bool).key') already exists, the data is overwritten.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
[](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/ 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/') if the data was succesfully added.
#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Parsing](IdleOfTheAgesLib.UI.Parsing 'IdleOfTheAgesLib.UI.Parsing').[IParserLibrary](IParserLibrary 'IdleOfTheAgesLib.UI.Parsing.IParserLibrary')

## IParserLibrary.RegisterUIModel<T>(string) Method

Registers a UI model to the library.

```csharp
IdleOfTheAgesLib.Result RegisterUIModel<T>(string modelName);
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.Parsing.IParserLibrary.RegisterUIModel_T_(string).T'></a>

`T`

The type of the UI model.
#### Parameters

<a name='IdleOfTheAgesLib.UI.Parsing.IParserLibrary.RegisterUIModel_T_(string).modelName'></a>

`modelName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The name of the UI model.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the UI model was succesfully registered, otherwise [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').
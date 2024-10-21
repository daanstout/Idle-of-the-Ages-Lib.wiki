#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Parsing](IdleOfTheAgesLib.UI.Parsing 'IdleOfTheAgesLib.UI.Parsing').[IParserLibrary](IParserLibrary 'IdleOfTheAgesLib.UI.Parsing.IParserLibrary')

## IParserLibrary.RegisterElementManager<T>(string) Method

Registers a parser to the library.

```csharp
IdleOfTheAgesLib.Result RegisterElementManager<T>(string tag);
```
#### Type parameters

<a name='IdleOfTheAgesLib.UI.Parsing.IParserLibrary.RegisterElementManager_T_(string).T'></a>

`T`

The type of the parser.
#### Parameters

<a name='IdleOfTheAgesLib.UI.Parsing.IParserLibrary.RegisterElementManager_T_(string).tag'></a>

`tag` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The tag the parser should parse for.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the parser was succesfully registered, otherwise [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').
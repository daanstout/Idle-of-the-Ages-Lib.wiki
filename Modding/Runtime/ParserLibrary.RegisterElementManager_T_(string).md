#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.UI.Parsing](IdleOfTheAgesRuntime.UI.Parsing 'IdleOfTheAgesRuntime.UI.Parsing').[ParserLibrary](ParserLibrary 'IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary')

## ParserLibrary.RegisterElementManager<T>(string) Method

Registers a parser to the library.

```csharp
public IdleOfTheAgesLib.Result RegisterElementManager<T>(string tag);
```
#### Type parameters

<a name='IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.RegisterElementManager_T_(string).T'></a>

`T`

The type of the parser.
#### Parameters

<a name='IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.RegisterElementManager_T_(string).tag'></a>

`tag` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The tag the parser should parse for.

Implements [RegisterElementManager&lt;T&gt;(string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Parsing.IParserLibrary.RegisterElementManager--1#IdleOfTheAgesLib_UI_Parsing_IParserLibrary_RegisterElementManager__1_System_String_ 'IdleOfTheAgesLib.UI.Parsing.IParserLibrary.RegisterElementManager``1(System.String)')

#### Returns
[IdleOfTheAgesLib.Result](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the parser was succesfully registered, otherwise [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').
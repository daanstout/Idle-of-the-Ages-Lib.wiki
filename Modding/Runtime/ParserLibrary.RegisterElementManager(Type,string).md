#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.UI.Parsing](IdleOfTheAgesRuntime.UI.Parsing 'IdleOfTheAgesRuntime.UI.Parsing').[ParserLibrary](ParserLibrary 'IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary')

## ParserLibrary.RegisterElementManager(Type, string) Method

Registers a parser to the library.

```csharp
public IdleOfTheAgesLib.Result RegisterElementManager(System.Type parserType, string tag);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.RegisterElementManager(System.Type,string).parserType'></a>

`parserType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of the parser.

<a name='IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.RegisterElementManager(System.Type,string).tag'></a>

`tag` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The tag the parser should parse for.

Implements [RegisterElementManager(Type, string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Parsing.IParserLibrary.RegisterElementManager#IdleOfTheAgesLib_UI_Parsing_IParserLibrary_RegisterElementManager_System_Type,System_String_ 'IdleOfTheAgesLib.UI.Parsing.IParserLibrary.RegisterElementManager(System.Type,System.String)')

#### Returns
[IdleOfTheAgesLib.Result](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the parser was succesfully registered, otherwise [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').
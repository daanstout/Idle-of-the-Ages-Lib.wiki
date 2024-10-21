#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Parsing](IdleOfTheAgesLib.UI.Parsing 'IdleOfTheAgesLib.UI.Parsing').[IParserLibrary](IParserLibrary 'IdleOfTheAgesLib.UI.Parsing.IParserLibrary')

## IParserLibrary.RegisterElementManager(Type, string) Method

Registers a parser to the library.

```csharp
IdleOfTheAgesLib.Result RegisterElementManager(System.Type parserType, string tag);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Parsing.IParserLibrary.RegisterElementManager(System.Type,string).parserType'></a>

`parserType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of the parser.

<a name='IdleOfTheAgesLib.UI.Parsing.IParserLibrary.RegisterElementManager(System.Type,string).tag'></a>

`tag` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The tag the parser should parse for.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the parser was succesfully registered, otherwise [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').
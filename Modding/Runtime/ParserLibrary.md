#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.UI.Parsing](IdleOfTheAgesRuntime.UI.Parsing 'IdleOfTheAgesRuntime.UI.Parsing')

## ParserLibrary Class

A library that stores all the parsers available.

```csharp
public class ParserLibrary :
IdleOfTheAgesLib.UI.Parsing.IParserLibrary
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ParserLibrary

Implements [IdleOfTheAgesLib.UI.Parsing.IParserLibrary](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Parsing.IParserLibrary 'IdleOfTheAgesLib.UI.Parsing.IParserLibrary')

| Constructors | |
| :--- | :--- |
| [ParserLibrary(IServiceLibrary, IParserLibrary)](ParserLibrary.ParserLibrary(IServiceLibrary,IParserLibrary) 'IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.ParserLibrary(IdleOfTheAgesLib.DependencyInjection.IServiceLibrary, IdleOfTheAgesLib.UI.Parsing.IParserLibrary)') | Initializes a new instance of the [ParserLibrary](ParserLibrary 'IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary') class. |

| Methods | |
| :--- | :--- |
| [GetElementManager(string)](ParserLibrary.GetElementManager(string) 'IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.GetElementManager(string)') | Gets the parser for the specific tag. |
| [GetElementManager&lt;T&gt;(string)](ParserLibrary.GetElementManager_T_(string) 'IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.GetElementManager<T>(string)') | Gets the parser for the specific tag. |
| [GetUIModel(string)](ParserLibrary.GetUIModel(string) 'IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.GetUIModel(string)') | Gets a UI model. |
| [RegisterElementManager(Type, string)](ParserLibrary.RegisterElementManager(Type,string) 'IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.RegisterElementManager(System.Type, string)') | Registers a parser to the library. |
| [RegisterElementManager&lt;T&gt;(string)](ParserLibrary.RegisterElementManager_T_(string) 'IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.RegisterElementManager<T>(string)') | Registers a parser to the library. |
| [RegisterUIModel(Type, string)](ParserLibrary.RegisterUIModel(Type,string) 'IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.RegisterUIModel(System.Type, string)') | Registers a UI model to the library. |
| [RegisterUIModel&lt;T&gt;(string)](ParserLibrary.RegisterUIModel_T_(string) 'IdleOfTheAgesRuntime.UI.Parsing.ParserLibrary.RegisterUIModel<T>(string)') | Registers a UI model to the library. |

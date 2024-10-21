#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.UI.Parsing](IdleOfTheAgesRuntime.UI.Parsing 'IdleOfTheAgesRuntime.UI.Parsing')

## ParserService Class

A service that parses HTML files into trees that can be used to create the UI.

```csharp
public class ParserService :
IdleOfTheAgesLib.UI.Parsing.IParserService
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ParserService

Implements [IdleOfTheAgesLib.UI.Parsing.IParserService](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Parsing.IParserService 'IdleOfTheAgesLib.UI.Parsing.IParserService')

| Constructors | |
| :--- | :--- |
| [ParserService(IFileLoader)](ParserService.ParserService(IFileLoader) 'IdleOfTheAgesRuntime.UI.Parsing.ParserService.ParserService(IdleOfTheAgesLib.IO.IFileLoader)') | Initializes a new instance of the [ParserService](ParserService 'IdleOfTheAgesRuntime.UI.Parsing.ParserService') class. |

| Methods | |
| :--- | :--- |
| [GetUI(string)](ParserService.GetUI(string) 'IdleOfTheAgesRuntime.UI.Parsing.ParserService.GetUI(string)') | Gets the root [IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode 'IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode') for building the UI for the provided ui element. |

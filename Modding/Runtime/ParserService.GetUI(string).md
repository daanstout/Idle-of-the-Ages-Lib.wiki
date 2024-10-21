#### [IdleOfTheAgesRuntime](index 'index')
### [IdleOfTheAgesRuntime.UI.Parsing](IdleOfTheAgesRuntime.UI.Parsing 'IdleOfTheAgesRuntime.UI.Parsing').[ParserService](ParserService 'IdleOfTheAgesRuntime.UI.Parsing.ParserService')

## ParserService.GetUI(string) Method

Gets the root [IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode 'IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode') for building the UI for the provided ui element.

```csharp
public IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode> GetUI(string uiName);
```
#### Parameters

<a name='IdleOfTheAgesRuntime.UI.Parsing.ParserService.GetUI(string).uiName'></a>

`uiName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The name of the UI to get.

Implements [GetUI(string)](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Parsing.IParserService.GetUI#IdleOfTheAgesLib_UI_Parsing_IParserService_GetUI_System_String_ 'IdleOfTheAgesLib.UI.Parsing.IParserService.GetUI(System.String)')

#### Returns
[IdleOfTheAgesLib.Result&lt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')[IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode 'IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.Result-1 'IdleOfTheAgesLib.Result`1')  
The root [IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode](https://docs.microsoft.com/en-us/dotnet/api/IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode 'IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode') for the UI.
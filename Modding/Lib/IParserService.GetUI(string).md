#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Parsing](IdleOfTheAgesLib.UI.Parsing 'IdleOfTheAgesLib.UI.Parsing').[IParserService](IParserService 'IdleOfTheAgesLib.UI.Parsing.IParserService')

## IParserService.GetUI(string) Method

Gets the root [HtmlNode](HtmlNode 'IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode') for building the UI for the provided ui element.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode> GetUI(string uiName);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Parsing.IParserService.GetUI(string).uiName'></a>

`uiName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The name of the UI to get.

#### Returns
[IdleOfTheAgesLib.Result&lt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')[HtmlNode](HtmlNode 'IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode')[&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')  
The root [HtmlNode](HtmlNode 'IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode') for the UI.
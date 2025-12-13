#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib\.UI\.Models](IdleOfTheAgesLib.UI.Models 'IdleOfTheAgesLib\.UI\.Models').[IElementBuilder](IElementBuilder 'IdleOfTheAgesLib\.UI\.Models\.IElementBuilder')

## IElementBuilder\.Build\(HtmlNode, StyleData\) Method

Builds a UI element based on the provided html and styles\.

```csharp
IdleOfTheAgesLib.Result<IdleOfTheAgesLib.UI.Models.IUIElement> Build(HtmlAgilityPack.HtmlNode html, IdleOfTheAgesLib.UI.Models.StyleData styleData);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Models.IElementBuilder.Build(HtmlAgilityPack.HtmlNode,IdleOfTheAgesLib.UI.Models.StyleData).html'></a>

`html` [HtmlAgilityPack\.HtmlNode](https://learn.microsoft.com/en-us/dotnet/api/htmlagilitypack.htmlnode 'HtmlAgilityPack\.HtmlNode')

The html to build\.

<a name='IdleOfTheAgesLib.UI.Models.IElementBuilder.Build(HtmlAgilityPack.HtmlNode,IdleOfTheAgesLib.UI.Models.StyleData).styleData'></a>

`styleData` [StyleData](StyleData 'IdleOfTheAgesLib\.UI\.Models\.StyleData')

The style data to use\.

#### Returns
[IdleOfTheAgesLib\.Result&lt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')[IUIElement](IUIElement 'IdleOfTheAgesLib\.UI\.Models\.IUIElement')[&gt;](Result_T_ 'IdleOfTheAgesLib\.Result\<T\>')  
The created UI element\.
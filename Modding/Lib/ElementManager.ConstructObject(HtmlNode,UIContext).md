#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Elements](IdleOfTheAgesLib.UI.Elements 'IdleOfTheAgesLib.UI.Elements').[ElementManager](ElementManager 'IdleOfTheAgesLib.UI.Elements.ElementManager')

## ElementManager.ConstructObject(HtmlNode, UIContext) Method

Constructs a UI element based on the node.  
  
If no element should be shown, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null') should be returned.

```csharp
public virtual IdleOfTheAgesLib.Result<object?> ConstructObject(IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode node, IdleOfTheAgesLib.UI.Elements.UIContext context);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Elements.ElementManager.ConstructObject(IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode,IdleOfTheAgesLib.UI.Elements.UIContext).node'></a>

`node` [HtmlNode](HtmlNode 'IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode')

The node that contains data about the element.

<a name='IdleOfTheAgesLib.UI.Elements.ElementManager.ConstructObject(IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode,IdleOfTheAgesLib.UI.Elements.UIContext).context'></a>

`context` [UIContext](UIContext 'IdleOfTheAgesLib.UI.Elements.UIContext')

The ui context to use while constructing the element.

#### Returns
[IdleOfTheAgesLib.Result&lt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](Result_T_ 'IdleOfTheAgesLib.Result<T>')  
The constructed UI element.
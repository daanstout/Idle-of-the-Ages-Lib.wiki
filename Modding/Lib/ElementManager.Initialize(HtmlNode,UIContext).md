#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Elements](IdleOfTheAgesLib.UI.Elements 'IdleOfTheAgesLib.UI.Elements').[ElementManager](ElementManager 'IdleOfTheAgesLib.UI.Elements.ElementManager')

## ElementManager.Initialize(HtmlNode, UIContext) Method

Allows the element manager to initialize the context or element with relevant data.

```csharp
public virtual IdleOfTheAgesLib.Result Initialize(IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode node, IdleOfTheAgesLib.UI.Elements.UIContext context);
```
#### Parameters

<a name='IdleOfTheAgesLib.UI.Elements.ElementManager.Initialize(IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode,IdleOfTheAgesLib.UI.Elements.UIContext).node'></a>

`node` [HtmlNode](HtmlNode 'IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode')

The node that contains data about the element.

<a name='IdleOfTheAgesLib.UI.Elements.ElementManager.Initialize(IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode,IdleOfTheAgesLib.UI.Elements.UIContext).context'></a>

`context` [UIContext](UIContext 'IdleOfTheAgesLib.UI.Elements.UIContext')

The ui context to use while constructing the element.

#### Returns
[Result](Result 'IdleOfTheAgesLib.Result')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the initialisation was succesful, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if something went wrong.
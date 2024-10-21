#### [IdleOfTheAgesLib](index 'index')
### [IdleOfTheAgesLib.UI.Elements](IdleOfTheAgesLib.UI.Elements 'IdleOfTheAgesLib.UI.Elements')

## ElementManager Class

The base class for UI elements.

```csharp
public abstract class ElementManager
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ElementManager

Derived  
&#8627; [ElementManager&lt;T&gt;](ElementManager_T_ 'IdleOfTheAgesLib.UI.Elements.ElementManager<T>')

| Methods | |
| :--- | :--- |
| [ConstructObject(HtmlNode, UIContext)](ElementManager.ConstructObject(HtmlNode,UIContext) 'IdleOfTheAgesLib.UI.Elements.ElementManager.ConstructObject(IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode, IdleOfTheAgesLib.UI.Elements.UIContext)') | Constructs a UI element based on the node.<br/><br/><br/>If no element should be shown, [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null') should be returned. |
| [Initialize(HtmlNode, UIContext)](ElementManager.Initialize(HtmlNode,UIContext) 'IdleOfTheAgesLib.UI.Elements.ElementManager.Initialize(IdleOfTheAgesLib.UI.Parsing.Trees.HtmlNode, IdleOfTheAgesLib.UI.Elements.UIContext)') | Allows the element manager to initialize the context or element with relevant data. |
| [Update(UIContext)](ElementManager.Update(UIContext) 'IdleOfTheAgesLib.UI.Elements.ElementManager.Update(IdleOfTheAgesLib.UI.Elements.UIContext)') | Updates the element to ensure the view changes when the state of the game changes. |
